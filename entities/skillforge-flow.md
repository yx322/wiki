---
title: SkillForge 端到端流程：从启动到一轮对话落地
created: 2026-11-17
updated: 2026-11-17
type: entity
tags: [skillforge, agent, architecture]
sources: []
confidence: high
---

[[skillforge]] 从启动到一轮对话完成的**动态全流程**（静态结构见 [[skillforge-architecture]]）。依据 yx 分支 ff973c1 源码逐点核实。

## 总览

```text
启动: serve → load_settings → load_extensions(内置→白名单) → 路由挂载
建连: WS/HTTP/SSE → build_context_from_request(提取token→外部UserAPI→user_id)
        → resolve_session → SessionBinding.set(attach否决→切sid→清注入→drop_pending)
        → [WS] 下发 {"type":"session"} 帧
一轮: chat 帧 → turn.start(hook) → Agent 工厂(每请求新建)
        → 记忆注入(checkpoint+增量) → skill.select(现全量) → system+技能片段
        → context.build(hook,顺手记宿主loop) → LLM 流式 while 循环
            ├ tool_calls → gate → 子进程(run.py, CONTEXT_* 注入)
            │    ├ skill_business 行级过滤 → 业务系统/OA 调用
            │    └ push_back → /admin/push → 块暂存 → PushManager → WS 前端
            │  工具结果回填 messages → 继续循环（≤ max_tool_steps=20）
            └ 无 tool_calls → write_assistant_message(同事务认领 blocks)
                → turn.complete(hook) → format_done → turn.sent(hook)
异常: request/stream 阶段 → turn.error(hook)
查询: type=ext / POST /ext/call → dispatch_event → history 七事件
```

## 阶段 0：启动（`skillforge serve`）

1. `cli.py` 读主配置（KDL）：`[auth]` / `[skills]` / `[llm]` / `[agent]` / `[memory]` / `[extensions]`
2. FastAPI lifespan 调 `load_extensions()`（ext/loader.py）：**内置扩展先加载**（`builtin/` 目录，当前不存在故空跑）→ 白名单 `enabled` 顺序逐个加载用户扩展——manifest 校验（name=目录名、api=1、entry 防穿越）→ 读扩展自己的 config → snapshot hooks/events → `register(api)`；**半途失败回滚快照**，不留半注册；`strict=true` 时加载失败中止启动
3. `get_user_resolver()` 单例：`mode=token` 且配了 `api_url` 才创建 DefaultUserResolver
4. 挂载路由：`/skills`、`/skills/{name}`、`POST /ext/call`、`POST /admin/push`、`GET /admin/extensions`、SSE、WS

## 阶段 1：建连（认证 + 会话绑定）

以 WS 为例（SSE 每请求一次，HTTP 按请求）：

1. `build_context_from_request`（server/auth.py）：按 `auth.token.extractors` 链提取 token（Header/Cookie/Query，第一个命中）→ DefaultUserResolver 按 `verify_as` 方式（默认 Header `access-token`）调外部 User API → 按 `auth.token.path` 挖出 `user_id` → `auth.vars` 从响应/请求注入 metadata。**验证失败/未配 api_url → 静默匿名继续**（ADR-0013 计划收紧为 401，未实施）；`static` 模式走配置假身份
2. `context.set_metadata("transport", "ws")` → 构造 `SessionBinding(context, "ws")`
3. `resolve_session`：客户端带了 id 直接用；否则 `dispatch_first("llm.session.resolve")`——history 扩展生成 uuidv7 并落库 `agent_sessions`（保证"生成了 id 必有会话记录"）；无扩展回落 shortuuid
4. `SessionBinding.set()` 固定顺序：`llm.session.attach`（history 校验 id+user_id 归属，不符抛 `HookRejected` → 发 error 帧关闭连接）→ 写 `context.session_id` → 清 `agent_visible_calls`（临时注入不跨会话）→ `drop_pending(old)`（丢旧会话未落库输入）→ `reset` → `attached`
5. 下发 `{"type":"session","session_id":"...","transport":"ws"}` 帧——修掉"后端生成了 id 前端拿不到"的断链

## 阶段 2：一轮对话（核心循环）

1. WS 主循环收到 `chat` 帧（帧类型：chat/call/ext/result/chunk/done）→ `turn.start` hook（streaming.py）
2. **Agent 工厂**（memory.py）：每请求创建独立 Agent + ConversationMemory——多用户隔离、独立记忆
3. `arun`（engine/llm.py，异步段）：
   - **记忆注入**：`ConversationMemory.get_context(sid)` 取 checkpoint + 增量消息，拼进 `messages = [system, *history, user]`（prefix checkpoint 压缩见 [[prefix-checkpoint]]）
   - **技能定位**：`skill.select`（provider 占位，现在核心 skills_registry 全量返回）→ `_build_skill_snippet` 把可见技能目录注入 system prompt
   - `await dispatch("llm.context.build", ContextEvent)`：扩展可原地增删 messages；**此处顺手记下宿主事件循环**，供同步线程的 `dispatch_blocking` 用
4. **while 工具循环**（同步线程，`max_tool_steps=20` 可配置）：
   - `client.chat.completions.create(stream=True, tools=_SKILL_TOOLS)`，流式增量累积并实时 emit 给前端
   - **有 tool_calls**：
     - `get_skill_instructions` / `get_skill_reference`：读 SKILL.md 正文 / references 文件
     - `run_skill_script`：**任务 gate**（tasks/task_items 完成状态检查）→ 起技能子进程
   - **技能子进程**（infra/script_executor）：`flatten_context_env` 注入 `CONTEXT_USER_ID` / `CONTEXT_SESSION_ID` / `CONTEXT_METADATA_TURN_ID` + push 端点 → 执行 `run.py`（typer）
     - 技能内部：`skill_business.resolve_visibility` 行级过滤（能看谁的数据）→ 调业务系统/OA（接口鉴权在外部）→ `push_back()` 推实时帧
     - 结果 `{data, error, code}` 以 `role=tool` 回填 messages → 继续循环
   - 步数用尽强制终止，防死循环
5. **完成分支**（无 tool_calls）：
   - `session_memory.write_assistant_message(sid, content)`——**同一事务**认领本轮 `session_message_blocks` 暂存块进 `session_messages.blocks`（按 user_id+session_id+turn_id 隔离，防跨轮误认领）
   - `dispatch_blocking("llm.turn.complete")` → history 扩展更新 `title`（首条用户消息截 40 字）/`last_message_at`
   - `yield RunCompletedEvent` → streaming 层记录 content → `format_done` + end_marker → `await dispatch("llm.turn.sent")`（客户端断连则不触发）
6. **失败分支**：请求失败（stage=request）/流异常（stage=stream）→ `RunErrorEvent` + `turn.error` hook

## 阶段 3：实时推送（本轮内随时发生）

```
技能脚本 push_back()   ← 自动带 CONTEXT_USER_ID / SESSION_ID / METADATA_TURN_ID
  → POST /admin/push
    → chat_blocks 按 (user_id, session_id, turn_id) 暂存 session_message_blocks
    → PushManager 查 user_id 的全部 WS 连接（每用户多条，11-19 重写）→ ws.send
前端实时收到 chart / table / AI 图片 / 表单帧 → 渲染
```

## 阶段 4：用户端事件（查历史 / 切会话）

`POST /ext/call` 或 WS `type=ext` 帧，同一 dispatcher：

1. 路由层（routes/ext.py）：`x-session-id` → build_context → **未认证且非 `auth:request:*` → 401 信封**
2. `dispatch_event`：事件名正则 → handler → `asyncio.wait_for(event_timeout=30s)` → 恒回 `{code,msg,data}` 信封（错误也编码在信封里，不吞请求）
3. history 七事件：create / attach / rename / pin / list（置顶前+keyset 分页）/ messages（带 blocks，前端恢复图表表格图片表单）/ delete（**四表同事务软删**：agent_sessions + session_messages + session_checkpoints + session_message_blocks；删的是当前会话则新建 uuidv7 并 adopt，回带 `current_session_id`）
4. handler 里 `await ev.adopt(sid)` = `SessionBinding.set()`——**同一连接切会话不重连**

## 阶段 5：CLI 路径（ask / chat）的差异

- 身份：`build_context_from_cli_config`——同步、**不经验证**，从 `[cli]` 配置和环境变量构造（开发工具形态）
- 扩展：同样 `load_extensions()`（技能 provider 需要），但**事件传输不挂载**——事件注册是惰性的、不会被调用
- 无 SessionBinding 场景：单请求单会话

## 关键不变量（全流程贯穿）

1. **身份只来自接入层**：payload 里的 user_id 无效；技能子进程信任 `CONTEXT_*` 环境变量
2. **上下文按 sid 现取**：换 sid 即空上下文，核心不清 LLM 状态；真问题是 pending 未落库（drop_pending 处理）
3. **blocks 同事务认领**：暂存与落库按 turn_id 隔离，中断/报错不会让上一轮的块串进下一轮
4. **gate 只拦 agent 工具路径**：HTTP 直调与 WS type=call 绕过任务 gate
5. **错误永不静默吞掉**：hook 异常隔离记日志、事件错误编码进信封、LLM 失败发 RunErrorEvent

## 参见

- [[skillforge]] — 实体页与架构演进
- [[skillforge-architecture]] — 静态分层架构图
- [[extension-mechanism]] — 扩展机制设计（ADR-0011）
- [[agent-loop]] — 引擎 while 循环的原理层
- [[prefix-checkpoint]] — 会话 checkpoint 压缩
- [[task-memory-ticket]] — 任务记忆 gate
- [[skill-form-param-collection]] — 表单化参数收集（推送/回调闭环）
