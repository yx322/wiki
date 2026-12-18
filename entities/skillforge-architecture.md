---
title: SkillForge 架构图
created: 2026-11-17
updated: 2026-12-18
type: entity
tags: [skillforge, architecture, agent]
sources: []
confidence: high
---

[[skillforge]] 的分层架构图与一轮请求时序（2026-11-17，yx 分支 ff973c1，依据源码逐点核实）。

> **2026-12-18 注**：本页基于 2026-11-17 的 yx 分支（ff973c1）。main 分支（2026-12-07，`8260212`）已改三处：① 核心不再内置 `_SKILL_TOOLS`，工具与提示词改由扩展经 `llm.tools` / `llm.system_prompt` 提供；② `skills_registry` 已删除，技能运行时是仓库根 `extensions/skills_fs` / `extensions/skills_tree`；③ 记忆、认证、会话元数据分别归 `extensions/memory_pg` / `auth` / `history`。图中相应位置按旧版读，新版说明见 [[skill-catalog]] 与 [[extension-mechanism]]。

## 一、分层架构

```text
                 ┌───────────────────────────────────────────┐
                 │        客户端（Web / 移动端 / CLI）          │
                 └──────┬──────────────────┬─────────────────┘
                        │ HTTP(SSE/POST)   │ WS 长连接
                        ▼                  ▼  (chat / call / ext / result 帧)
┌─────────────────────────────────────────────────────────────────┐
│ skillforge serve — server/api.py（FastAPI，lifespan 加载扩展）     │
│                                                                 │
│ ① 接入层 auth.py（每个入口都过，WS 建连验一次）                     │
│    extractors(Header/Cookie/Query) → 外部UserAPI(verify_as)      │
│    → AgentContext(user_id + metadata)；static 模式=配置假身份     │
│                                                                 │
│ ② 会话原语 session.py                                            │
│    resolve_session → SessionBinding.set():                      │
│    attach否决校验→切sid→清agent_visible_calls→drop_pending       │
│    →llm.session.reset→attached（同连接切换，不重连）               │
│                                                                 │
│ ③ 扩展机制 ext/（ADR-0011）                                       │
│    loader  : 白名单 + 内置先载 + 失败事务回滚（builtin/ 未建）      │
│    hooks   : 9 个 llm.* 生命周期埋点；skill.* provider 占位        │
│    bus     : 事件 RPC，WS type=ext 与 POST /ext/call 共 dispatcher│
│    extensions/history : agent_sessions(uuidv7/置顶/软删)+7事件    │
│                                                                 │
│ ④ 引擎 engine/llm.py（ADR-0006，while 工具循环，openai SDK 直连）  │
│    arun: await dispatch(context.build) ← 记宿主 loop             │
│    while: 有 tool_calls → _SKILL_TOOLS 三工具 → dispatch_blocking│
│           无 tool_calls → 写库 → turn.complete（两个完成分支）     │
│           失败 → turn.error；上限 max_tool_steps=20               │
│    _SKILL_TOOLS: get_skill_instructions / get_skill_reference /  │
│                  run_skill_script（gate 在引擎侧）                │
│                                                                 │
│ ⑤ 记忆 mem/（PostgreSQL，ADR-0007）                               │
│    conversation.py : session_messages + checkpoints（checkpoint  │
│                      注入 + 增量）                                │
│    task.py         : tasks/task_items（多步任务 gate）             │
│    long_term.py    : memories                                    │
│    chat_blocks.py  : session_message_blocks（结构化块暂存表）      │
│                                                                 │
│ ⑥ 推送 push_back.py + server/push.py                             │
│    PushManager: user_id → 多条 WS 连接                            │
└────┬───────────────┬────────────────┬───────────────┬───────────┘
     ▼               ▼                ▼               ▼
 PostgreSQL        LLM API         外部 User API    技能子进程
 (三层记忆+会话    (OpenAI 兼容)    (token→user_id   （见下）
  +agent_sessions  无 response_     唯一事实源在
  +blocks)         format 透传)     外部系统)
```

## 二、技能子进程与技能面

```text
技能子进程（script_executor：子进程 + flatten_context_env 注入 CONTEXT_*）
   │
   ├─ skills_registry：目录扫描 + SKILL.md frontmatter + typer 内省
   │    （ADR-0012 计划整体迁入 builtin/skills_fs provider，未实施）
   ├─ 任务 gate：run_skill_script 前查 tasks/task_items 完成状态
   ├─ skill_business.resolve_visibility：行级数据可见性
   │    （super_admin 全部 / dept_head 本部门树 / employee 仅自己）
   │    —— 技能脚本自行调用，过滤业务查询；核心不感知
   ├─ 业务系统 / OA 调用：接口级鉴权在外部（authority 唯一事实源）
   └─ push_back()：自动带 CONTEXT_USER_ID / SESSION_ID / TURN_ID
         → POST /admin/push → chat_blocks 暂存（chart/table/image/form）
         → PushManager 按 user_id 推 WS 前端
         → assistant 落库时同事务认领进 session_messages.blocks
```

## 三、一轮 WS 对话时序

```text
建连: auth验证 → resolve_session(id) → binding.set → 下发 {"type":"session"} 帧
帧 chat: turn.start(hook) → arun
   ├─ 记忆注入(checkpoint+增量) → context.build(hook,顺手记loop) → LLM 流式
   ├─ 有 tool_calls: dispatch_blocking(skill.load/execute) → gate → 子进程
   │     └─ 技能内 push_back → 前端实时收图表/表单帧（本轮可多次）
   │        工具结果回填 messages → 继续循环
   └─ 无 tool_calls: 写 assistant（同事务认领 blocks）→ turn.complete(hook)
         → format_done → turn.sent(hook)；任一失败 → turn.error(hook)
收 ext 帧: POST/WS → dispatch_event → history 扩展 → {code,msg,data} 信封
```

## 要点

**接入层管"你是谁"，扩展面管"生命周期 + 用户端接口"，引擎管"while + 工具回填"，记忆管"三张表"，技能面管"业务逻辑 + 行级可见性"，鉴权权威始终在外部业务系统**——skillforge 自己只做身份解析和调度，不存用户、不判权限。

## 参见

- [[skillforge]] — 实体页与架构演进
- [[extension-mechanism]] — 扩展机制设计（ADR-0011）
- [[agent-loop]] — 引擎 while 循环的原理层
- [[skill-form-param-collection]] — 表单化参数收集（推送/回调闭环）
- [[task-memory-ticket]] — 任务记忆 gate
