---
title: SkillForge 扩展机制（ADR-0011）
created: 2026-11-17
updated: 2026-12-18
type: concept
tags: [agent, skillforge, architecture]
sources: []
confidence: high
---

SkillForge 在 ADR-0011（2026-11-26 接受）落地的扩展机制，把框架从"功能容器"改成"协议容器"：核心只定义扩展怎么进来、在哪些时刻被通知、怎么对外交付接口，业务语义全部外移到进程内可信扩展。

## 设计出发点

三个散在路由层、没有挂载点的结构性问题：

1. **不可替换**：会话 id 生成在 ws/sse 各写一遍，换 uuidv7 要改框架代码
2. **不可复用**：会话列表/删除/附着是每个前端的固定需求，每个项目重写一遍后端接口
3. **不可观测**：加"自动标题、最后活跃时间"必须侵入 engine

设计目标：受控扩展面——固定目录 + 主配置白名单 + 扩展自带配置，既能参与核心流程，也能向用户端交付接口。

## 内核边界

**核心不知道任何会话表，也不做会话 CRUD**。建/删/列/读是业务语义（标题策略、置顶、软删、分页），留在核心就会长进框架。核心只保留一个原语：SessionBinding 切换会话绑定。

扩展是同进程可信代码，白名单即安全边界，不做沙箱——扩展要直接写 PG、参与 turn 生命周期，子进程化会把每次 hook 变成 IPC。

## 双扩展面

| | hooks | events |
|---|---|---|
| 方向 | 框架 → 扩展（通知/询问） | 用户端 ⇄ 扩展（RPC） |
| 形态 | 具名埋点 + 事件对象 | `<ns>:request/:response:<action>` |
| 典型用途 | 会话落库、自动标题、上下文注入 | 建会话、列会话、附会话、删会话、登录 |

区别不在同步性（都是异步），在调用方向与归属。hooks 解决"生命周期不可观测"，events 解决"前端重复实现固定接口"。

## 三种 hook 语义

- **普通 hook**（llm.turn.* 等）：叠加观察，多 handler 按 priority 升序，单个异常隔离记日志、不影响主流程
- **provider hook**（skill.catalog/select/load/execute）：单 handler，第二个注册在加载期报错——表达"换实现"不是"叠加观察"，替换必须显式 disabled 旧的
- **链式 hook**（auth.authenticate，ADR-0013）：首个非 None 胜出——Cookie 会话与服务间 token 凭据来源互不重叠，可并存
- **否决型**（llm.session.attach）：抛 HookRejected 立即中断——校验类逻辑必须能拒绝操作，而不是只能旁观

事件对象统一收一个 dataclass（Session/Context/Turn 三族），加字段不破坏已有扩展——兼容性靠"宽入参对象"而不是版本化的接口签名。

## 事件协议

- 信封沿用前端既有 `{code, msg, data}`，错误码沿用 HTTP 语义（400/401/404/409/500/504）——同一前端不搞两套契约
- response 事件名由框架从 request 自动推导；客户端不给 id 时框架生成并回填 reply_to——配对不需要客户端配合
- 身份只信连接上下文，payload 不参与判定；唯一例外 `auth:request:*` 匿名可达（否则过期 Cookie 会挡住重新登录）
- WS 与 HTTP 是同一 dispatcher 的两个适配器；REST 不再是接口本体，只是其中一种传输

## 会话模型

- 上下文按 session_id 现取，**换 sid 即空上下文**——"重置上下文"不需要任何动作；真问题是旧会话未落库的 pending 输入，由 drop_pending 处理
- SessionBinding.set() 固定顺序：attach 校验（可否决）→ 写 sid → 清 agent_visible_calls（临时注入不得跨会话）→ drop_pending → reset → attached——每步对应一类"跨会话泄漏"隐患
- 切换不要求重连——重连多一次握手、丢未完成的流、前端要管连接生命周期
- 埋点规范：贴着已有状态变更行插，不在纯计算中间插针；一个名字一种语义（turn.complete=已落库 vs turn.sent=已出字节，不合并）

## 加载与失败策略

- 白名单是唯一启用来源，不扫描未列出目录；加载顺序即优先级，可预期
- namespace 全局唯一 + 内置扩展先加载 + 替换内置必须先 disabled——构成"内置可被替换"的规则基础
- 事务性加载：register 半途抛异常回滚 hooks/events 快照，不留半注册状态
- 失败默认隔离（记 ERROR 跳过）；strict=true 宁可启动失败——不要带着缺失的会话接口对外服务
- v1 不做热重载：进程内注册无法安全撤销，改扩展即重启

## 落地状态（2026-12-07 更新，main `8260212`）

- **已实施**（2026-11-17，yx 分支）：src/skillforge/ext/（loader/hooks/bus/manifest/api）、session.py、POST /ext/call、GET /admin/extensions；旧临时实现（sessions 表 + trg_touch_session 触发器 + /api/session-memory/* REST）整体删除
- **history 扩展**（第一个住户）：agent_sessions 表（uuidv7/置顶/软删除）+ 七个事件（create/attach/rename/pin/list/messages/delete）+ 三个 hook（resolve/attach/turn.complete 自动标题）；结构化块（chart/table/image/form）经 session_message_blocks 暂存、assistant 落库时同事务认领进 session_messages.blocks，超 256KB 截断
- **ADR-0012/0013/0015 已实施**（2026-12-07 main）：ADR-0012 的 skill、ADR-0013 的 auth、ADR-0015 的 memory 全部外移为仓库根 `extensions/` 下的扩展（`skills_fs` / `skills_tree` / `auth` / `memory_pg` / `history`）；`builtin/` 目录取消，扩展不再分内置/外部，启用只看 `[extensions] enabled`。核心只经 provider hook 访问：`skill.*`、`auth.authenticate`（链式）、`memory.open`（provider）、`memory.task.gate`（链式）
- **ADR-0014 扩展面收敛**：核心不再内置任何工具 schema 与提示词；`llm.tools`（`ToolSpec`，含 `uses_quota`）与 `llm.system_prompt` 由扩展提供。技能目录两版的对比见 [[skill-catalog]]

## 被否方案（设计负空间）

| 被否 | 原因 |
|---|---|
| 核心拥有会话 CRUD | 业务长进框架，扩展机制变空壳 |
| REST 端点作固定接口 | 每接一个前端就要服务端加端点——正是要解决的根源 |
| 触发器隐式建会话 | 生命周期藏进 DB，没有"新建"动作，禁用后成残留 |
| events 作扩展间总线 | 定位错误：events 是对用户端的接口，扩展间协作将来另立机制 |
| 多 provider 合并 | skill 名冲突无法裁决；换后端是替换不是叠加 |
| 认证失败降级匿名 | 坏 token 被当匿名是安全降级；认领即负责，失败即拒绝 |
| 切会话重建上下文 | 掩盖 pending 未落库真问题（已由 drop_pending 处理） |
| 扩展沙箱 | 子进程化把每次 hook 变成 IPC；白名单已足够表达可信 |

## 参见

- [[skillforge]] — SkillForge 实体页
- [[agent-loop]] — 自研引擎的 while 工具循环
- [[task-memory-ticket]] — 任务记忆 gate
- [[prefix-checkpoint]] — 会话 checkpoint 压缩
- [[agent-memory]] — 记忆架构
