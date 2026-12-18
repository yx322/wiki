# Wiki Log

> Chronological record of all wiki actions. Append-only.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, archive, delete
> When this file exceeds 500 entries, rotate: rename to log-YYYY.md, start fresh.

## [2026-07-21] create | Wiki initialized
- Domain: 数据工程与 AI 应用开发（湖仓架构、向量搜索、电商系统、LLM Agent）
- Location: D:\wiki
- Structure created with SCHEMA.md, index.md, log.md
- Raw sources available at D:\md (24 files + 3 subdirectories)

## [2026-07-21] ingest | SurrealDB 批次（6篇源文档）
- Raw: 5 files copied to raw/articles/
- Created: entities/surrealdb.md, entities/dashscope.md
- Created: concepts/hnsw-index.md, concepts/hybrid-search.md, concepts/ngram-analyzer.md, concepts/rrf-fusion.md, concepts/search-linear.md, concepts/embedding-migration.md
- Created: comparisons/ollama-vs-dashscope.md
- Total new pages: 9

## [2026-07-21] ingest | 湖仓/Iceberg/OSS 批次（9篇源文档）
- Raw: 9 files copied to raw/articles/
- Created: entities/iceberg.md, entities/delta-lake.md, entities/duckdb.md, entities/polars.md, entities/risingwave.md, entities/oss.md, entities/pyiceberg.md, entities/iceberg-rest-catalog.md
- Created: concepts/lakehouse.md, concepts/iceberg-small-file-problem.md, concepts/iceberg-cow-problem.md, concepts/cap-theorem.md, concepts/cdc-vs-api-sync.md, concepts/polars-iceberg-oss-tables.md
- Total new pages: 14

## [2026-07-21] ingest | LLM/Agent 批次（10篇源文档）
- Raw: 10 files copied to raw/articles/
- Created: concepts/llm-fundamentals.md, concepts/llm-prompt-patterns.md, concepts/llm-overthinking.md, concepts/agent-compound-interest.md, concepts/agent-memory.md, concepts/graph-memory.md, concepts/kv-cache.md, concepts/agent-usage-patterns.md
- Total new pages: 8

## [2026-07-21] ingest | 综合批次（7篇源文档）
- Raw: 7 files copied to raw/articles/
- Created: concepts/ecommerce-search.md, concepts/automation-skill-workflow.md, concepts/data-pipeline-workflow.md, concepts/lance-oss-compatibility.md, concepts/task-data-pipeline.md
- Created: entities/skillforge.md
- Total new pages: 6

## [2026-07-21] ingest | KV 存储引擎批次（2篇源文档）
- Raw: kv-storage-engine.md (948 lines), object-keyspace-mapping.md (656 lines)
- Created: entities/fjall.md, entities/slatedb.md, entities/surrealkv.md, entities/openraft.md
- Created: concepts/composite-key-encoding.md, concepts/design-patterns.md, concepts/okm-framework.md, concepts/application-mvcc.md, concepts/wisckey-separation.md, concepts/raft-consensus.md, concepts/two-architecture-paths.md, concepts/sql-vs-kv-pipeline.md, concepts/agent-memory-kv.md, concepts/openresty-kv-gateway.md
- Created: comparisons/embedded-kv-vs-redis.md
- Updated: SCHEMA.md (新增嵌入式 KV 标签体系)
- Total new pages: 15

## [2026-07-21] update | Delta Lake 物理存储结构补充
- Updated: entities/delta-lake.md (新增"简单理解"、"物理存储结构"、"与直接存 Parquet 的区别"、"数据查询链路"四个章节)
- Added cross-references: [[oss]]、[[duckdb]]
- Sources: 飞书对话（2026-07-21）

## [2026-07-21] create | B-Tree vs 红黑树
- Created: concepts/btree-vs-redblack-tree.md
- 红黑树=内存瘦高个（指针瞬移），B-Tree=磁盘矮胖子（打包数据压树高）
- Cross-references: fjall, sql-vs-kv-pipeline, composite-key-encoding

## [2026-07-21] update | B-Tree vs 红黑树：磁盘 IO 深度解释
- Updated: concepts/btree-vs-redblack-tree.md（新增"什么是磁盘 IO"、"磁盘 IO 到底有多慢"、"为什么磁盘 IO 这么慢"、"为什么 B-Tree 要矮胖"四个章节）
- Added: 延迟对比表（L1 缓存→HDD，纳秒到毫秒的 6 个数量级差距）
- Added: 10 亿数据查找的数学推导（红黑树 30 次 IO vs B-Tree 3 次 IO）
- Updated: D:\md\btree-vs-redblack-tree.md（同步扩展内容）

## [2026-07-21] create | 存储进化链
- Created: concepts/storage-evolution-chain.md
- 红黑树→B-Tree→LSM-Tree→开放表格式，四级跃迁驱动力
- Raw: D:\md\storage-evolution-chain.md
- Updated: concepts/btree-vs-redblack-tree.md（交叉引用）
- Updated: index.md

## [2026-07-21] ingest | 两阶段搜索流水线（1篇源文档）
- Raw: search-engine-two-stage-pipeline.md
- Created: concepts/two-stage-search-pipeline.md
- Updated: hybrid-search.md, rrf-fusion.md, hnsw-index.md, ecommerce-search.md (交叉引用)
- Total new pages: 1

## [2026-07-21] update | RRF 深度补充（传统归一化失效 + 三大算法优势）
- Updated: concepts/two-stage-search-pipeline.md (新增传统归一化失效分析 + RRF 三大归一化优势 + 五大算法优势扩展为 a~e)
- Updated: concepts/rrf-fusion.md (新增传统归一化失效分析 + 三大纯算法优势 + 其他算法优势)
- Sources: raw/articles/search-engine-two-stage-pipeline.md (追加内容)

## [2026-07-21] ingest | N-gram 与 BM25 对话记录（1篇源文档）
- Raw: ngram-bm25-analysis.md
- Created: concepts/bm25.md (BM25 概率排序算法完整解析)
- Updated: index.md (新增 BM25 条目)
- Total new pages: 1

## [2026-08-13] ingest | 语言设计与 ECS 批次（5篇源文档）
- Raw: entity-component-system.md, modern-language-design.md, query-language-design.md, kv-storage-engine.md (补充), kdl-vs-config-formats.md
- Created: concepts/ecs-entity-component-system.md, concepts/modern-language-design.md, concepts/query-language-design.md, concepts/kdl-config-formats.md, concepts/kv-advanced-encoding.md
- Note: kv-storage-engine.md 已在 KV 批次完整摄入，本次补充高级编码技术页面
- Total new pages: 5

## [2026-08-18] ingest | ADR-0005 任务记忆讨论记录
- Raw: adr-0005-task-memory.md (D:\md\ADR-0005-任务记忆讨论记录.md)
- Created: concepts/task-memory-ticket.md (任务记忆/Ticket：多步 SKILL 任务态隔离)
- Created: concepts/agent-status-bar.md (Agent 状态列：上下文末尾注入元信息，防闲聊带跑)
- Cross-references: agent-memory, kv-cache, skillforge, llm-fundamentals
- Total new pages: 2

## [2026-08-20] ingest | SQL 注入与参数化查询（1篇源文档）
- Raw: sql-injection-parameterized-queries.md (D:\md\sql-injection-parameterized-queries.md)
- Created: concepts/sql-injection-parameterized-queries.md (SQL 注入原理、占位符、AI 生成 SQL 安全防护)
- Sources: order-analytics 实际代码分析
- Total new pages: 1

## [2026-08-20] ingest | 模型参数量与量化（1篇源文档）
- Raw: model-parameters-quantization.md (D:\md\model-parameters-quantization.md)
- Created: concepts/model-parameters-quantization.md (参数量决定智商上限，量化决定运行门槛)
- Total new pages: 1

## [2026-08-20] ingest | NPU vs GPU 对比（1篇源文档）
- Raw: npu-vs-gpu.md (D:\md\npu-vs-gpu.md)
- Created: concepts/npu-vs-gpu.md (NPU 推理能效比碾压 GPU，GPU 通用算力和大模型训练占统治地位)
- Total new pages: 1

## [2026-08-20] ingest | 传统模型 vs MoE 模型（1篇源文档）
- Raw: traditional-vs-moe-models.md (D:\md\traditional-vs-moe-models.md)
- Created: concepts/traditional-vs-moe-models.md (稠密模型全参数激活，MoE 路由网络动态指派专家)
- Total new pages: 1

## [2026-08-20] ingest | SkillForge 项目解析（8篇源文档）
- Raw: skillforge-overview.md, skillforge-memory-system.md, skillforge-direct-invocation.md, skillforge-emergent-skills.md, skillforge-module-map.md
- Created: concepts/emergent-skill.md (涌现式 SKILL：图可达性替代 ACL)
- Created: concepts/prefix-checkpoint.md (不可变 checkpoint + KV cache)
- Created: concepts/skill-direct-invocation.md (直接调用 + 推送机制)
- Updated: entities/skillforge.md (交叉引用)
- Output: D:\md\skillforge-analysis\ (8篇整理文档)
- Total new pages: 3

## [2026-08-18] ingest | 网络协议深度解析（1篇源文档）
- Raw: network-protocols-deep-dive.md (D:\md\网络协议深度解析-HTTP-SSE-WebSocket-HTTP3.md)
- Created: concepts/sse-server-sent-events.md (SSE 服务器推送事件)
- Created: concepts/websocket.md (WebSocket 协议)
- Created: concepts/http3-quic.md (HTTP/3 与 QUIC)
- Created: concepts/bloom-filter.md (布隆过滤器)
- Total new pages: 4

## [2026-08-18] ingest | 剩余文件处理（3篇源文档）
- Raw: unified-data-layer.md, engineering-mindset-and-competence.md
- Created: concepts/unified-data-layer.md (统一数据层架构：SurrealDB 多模型统一)
- Created: concepts/engineering-mindset.md (工程思维与工程素养)
- Skipped: 解释 Skillforge 文件.md (内容已被 entities/skillforge.md 覆盖)
- Total new pages: 2

## [2026-09-03] ingest | MySQL CDC → RisingWave → Iceberg (Lakekeeper + OSS) 对话记录（1篇源文档）
- Raw: cdc-risingwave-iceberg-lakekeeper-dialog.md (D:\md\cdc-risingwave-iceberg-lakekeeper-对话记录.md)
- Created: entities/lakekeeper.md (自建 Iceberg REST Catalog，标准协议，元数据存 PG，server 注册进 Warehouse 是最常见坑)
- Created: comparisons/sync-on-query-vs-cdc.md (asw Sync-on-Query 客户端写入 vs search-todo CDC 流式：复杂度藏在代码里 vs 摆在 docker-compose 里)
- Updated: entities/iceberg-rest-catalog.md (+参见 lakekeeper)
- Updated: entities/risingwave.md (+参见 lakekeeper / sync-on-query-vs-cdc)
- Updated: concepts/task-data-pipeline.md (+参见 lakekeeper / sync-on-query-vs-cdc)
- Total pages: 78

## [2026-09-07] ingest | DeepAgent 基于 LangChain 新功能对话记录（1篇源文档，10轮Q&A）
- Raw: deepagent-langchain-dialog.md (D:\md\langgraph-Deepagent-skill-compare\DeepAgent基于LangChain新功能-Zai对话记录.md)
- Created: entities/deepagents.md (LangGraph 薄封装，todo/子代理/虚拟文件系统，编排框架≠推理引擎)
- Created: comparisons/skill-vs-framework.md (编排智能放模型上下文 vs 放框架代码，光谱右移，skillforge 定位论证)
- Created: concepts/agent-cache-memory-optimization.md (语义缓存/工具缓存/推理链缓存/分层记忆四级优化，压缩率~80%)
- Updated: concepts/emergent-skill.md (+参见 skill-vs-framework / deepagents)
- Total pages: 81

## [2026-09-07] ingest | Skill 表单化参数收集方案对话记录（1篇源文档）
- Raw: skillforge-form-param-collection-dialog.md (D:\md\skillforge-analysis\09-表单化参数收集方案-json-render对话记录.md)
- Created: concepts/skill-form-param-collection.md (缺参推 json-render 表单 + hidden 带参回调，LLM 零参与，无状态设计)
- Updated: index.md (Total pages: 82)
- 状态：方案确认完毕待实施（push_form + typer 内省生成 schema + calls.py 兜底校验）

## [2026-09-14] create | 激活函数与损失函数（对话整理）
- Source: 对话内容（无 raw 文件，sources 为空）
- Created: concepts/activation-loss-functions.md (激活函数引入非线性 Sigmoid→SwiGLU 演进；损失函数 MSE/MAE/Huber/BCE/CE/Focal；LLM 训练=词表上交叉熵；两者关系与训练闭环)
- Updated: SCHEMA.md (taxonomy 新增 deep-learning 标签)
- Updated: index.md (Concepts +1, Total pages: 83)

## [2026-09-14] update | skill-direct-invocation（推送/回调机制与代码同步）
- Updated: concepts/skill-direct-invocation.md（按 skillforge yx 分支 1f5e530 代码事实重写）
- 新增：身份链路（token→User API→user_id）、环境变量注入表（CONTEXT_USER_ID/SKILLFORGE_*_ENDPOINT）
- 修正：推送映射从"token 映射"改为 user_id → WS _verified 表；PushManager 404/502 语义
- 新增：回调闭环（push_back_call + action 子命令，action 作者手写、typer 命名规则 get_command_name）
- Updated: index.md（skillforge 行补充推送/回调闭环描述）

## [2026-09-14] update | skill-vs-framework（对话补记：赌注与退路）
- Updated: comparisons/skill-vs-framework.md（新增"对话补记：赌注与退路（原话）"一节，原话引用保持不改动）
- 内容：框架路线 vs skill 路线的确定性来源分歧；模型每强一代光谱右移一格；退路=外面包薄 LangGraph/自写 checkpoint 循环，核心资产与执行骨架解耦
- Updated: frontmatter updated → 2026-09-14

## [2026-09-14] create | 为什么需要开放表格式（对话整理）
- Source: 对话内容（无 raw 文件，sources 为空）
- Created: concepts/why-open-table-format.md (对象存储只有文件没有表；Hive 时代五大痛点；表格式补回 ACID/隔离/演化/时间旅行/裁剪/增量；开放=无厂商锁定)
- Updated: index.md (Concepts +1, Total pages: 84)

## [2026-09-14] create | 开放表格式四大核心能力（对话整理）
- Source: 对话内容（无 raw 文件，sources 为空）
- Created: concepts/table-format-four-capabilities.md (事务=原子提交元数据指针；一致性=快照隔离MVCC+乐观并发；Schema=按字段ID对应免重写；版本控制=表的Git快照/回滚/增量；四能力闭环)
- Updated: index.md (Concepts +1, Total pages: 85)

## [2026-09-14] create | Embedding 与语义空间映射（对话整理）
- Source: 对话内容（无 raw 文件，sources 为空）
- Created: concepts/embedding-semantic-space.md (原始空间距离无意义；embedding=度量重排非单纯压缩；同模型才可比；先embedding再算距离是必然流程；与激活函数同属表征重排思想)
- Updated: index.md (Concepts +1, Total pages: 86)

## [2026-09-14] create | Daft 分布式多模态 DataFrame（对话整理）
- Source: 对话内容（无 raw 文件，sources 为空）
- Created: entities/daft.md (Rust 引擎 + Ray 分布式；多模态一等公民 Image/Tensor/Embedding；与 Polars 定位分野；Iceberg 集成可绕 OSS Tables 写入问题)
- Updated: index.md (Entities +1, Total pages: 87)
- 补充：与本项目 Polars 用法的选型结论（不迁移；唯一关注点=Iceberg 写 OSS Tables；再评估触发条件两条）
- Updated: frontmatter updated → 2026-09-14（同日）

## [2026-09-14] update | daft（查证修正）
- 查证官方文档：Daft Iceberg 集成基于 PyIceberg（非 Rust-native），OSS Tables 写入问题在 Daft 上原样存在
- 修正选型结论：逐文件核实 Polars 现有角色（asw ETL+Delta merge / query_oss markdown / sync ETL），Daft 均无替代价值
- 关键事实：Daft Iceberg 读尚不应用 V2 equality deletes（roadmap），对 RW merge-on-read 表同样读出重复行
- 前一条"可绕 OSS Tables 写入问题"的结论作废；新增真实进场时机三条（equality deletes 落地/单机放不下/多模态管道）

## [2026-09-14] update | daft（页面重整）
- 结构重排：Iceberg 集成单列一节（基于 PyIceberg；读=分布式 IO+下推，写=append/overwrite 无 upsert；不支持 V2 equality deletes）
- 合并"生态与 I/O"与"查证修正"两节去重；外部白皮书 md 评估结论融入（Arrow 零拷贝、无 JVM、daft-ext 存疑未收录）
- 补充：RisingWave CDC 流式 upsert 不可被 Daft 替代（批处理引擎无变更捕获）
- [[iceberg-reader|IcebergDedupReader]] 链接指向 search-todo 手写去重读取器

## [2026-09-29] create | Agent 循环（对话整理，原话保留）
- Source: 对话内容（用户要求一字不改写入）
- Created: concepts/agent-loop.md (while+工具回填本质；messages 不变量；五个工程问题——终止条件/流式拼装/错误喂回/记忆终局写/注入点前置；框架填空题对比 LangGraph/skillforge/Claude Code；与 prefix-checkpoint/Fluxen patch 的"别重发没变的部分"连线)
- Updated: index.md (Concepts +1, Total pages: 88)

## [2026-09-30] create | KV Cache 与 Prompt Caching 与 Prefill（对话整理）
- Source: 对话内容（三轮递进：KV Cache 单次生成内复用 → Prompt Caching 跨请求复用 → Prefill 两阶段负载）
- Created: concepts/kv-cache-prompt-caching-prefill.md (KV Cache 原理/显存账/优化技术；Prompt Caching 各平台策略表/逐字节匹配黄金法则/自托管 RadixAttention/缓存雪崩故事；Prefill vs Decode compute-bound vs memory-bound/算术强度/chunked prefill/PD 分离)
- Updated: index.md (Concepts +1, Total pages: 89)

## [2026-09-30] create | Auto-Compact vs 尾提示词压缩对比（对话整理）
- Source: 对话内容（Claude Code Auto-Compact 拆解 + 与 skillforge Prefix Checkpoint 对比）
- Created: comparisons/auto-compact-vs-tail-prompt-compression.md (type: comparison。Auto-Compact 五步流程+九段式 meta-prompt+失效模式；三大差异——推倒重来vs滚动换底/专门摘要调用vs搭便车/九段式vs一句话（有回查通道才敢丢细节）；选型对照；可借鉴点——廉价清理工具输出、回查通道)
- Updated: index.md (Comparisons +1, Total pages: 90)

## [2026-10-09] create | 窄 CoT 与薄循环工具试错（对话整理）
- Source: 对话内容（CoT 有效场景/缺点局限/窄 CoT+薄循环的分工）
- Created: concepts/narrow-cot-thin-loop.md (窄=约束在工具链拆解+边界检查；工具试错 vs 脑内推演对比表；两者拼合的完整形态（微型导航散布循环中）；CoT 四个机制层缺陷+工程代价；有效/无效判据——答案在参数还是环境)
- Updated: index.md (Concepts +1, Total pages: 91)

## [2026-10-28] create | Rust 多线程入门：Arc + Mutex + thread::spawn（对话整理）
- Source: 对话内容（代码逐行讲解 + Arc::clone 深度剖析 + for 循环逐步执行 + unwrap/Result 机制四轮递进）
- Created: concepts/rust-arc-mutex-threading.md (Arc/Mutex 为何成对出现；clone 复制指针而非数据+原子引用计数；变量遮蔽与 move 的必要性；loop 三步流程+乱序打印原理；lock/MutexGuard/锁中毒；unwrap 与 Result 家族；::与. 语法速记；常见坑表)
- Updated: SCHEMA.md (新增"编程语言"标签组 + rust 标签)
- Updated: README.md (知识版图新增"🦀 Rust 学习"标题, Total pages: 92)
- Updated: index.md (Concepts +1, Total pages: 92)

## [2026-11-17] create | 从 Chatbot 到 Agentic AI：大模型演进方向（对话整理，原话保留）
- Source: 对话内容（无 raw 文件，sources 为空）
- Created: concepts/chatbot-to-agentic-ai.md（三层演进：基础模型从直觉反应到深度思考 CoT/ToT/ReAct；工程生态从单一对话框到多 Agent 编排；行业阵痛——上下文鸿沟、Demo→鲁棒性/误差累积）
- Inline links：Chain-of-Thought→[[narrow-cot-thin-loop]]、ReAct→[[agent-loop]]；文末新增「参见」节
- 修复聊天损坏的加粗标记两处（迈进/「无限心智」），措辞未动
- Updated: index.md (Concepts +1, Total pages: 93)
- Updated: README.md（徽章 91→93 补齐上次漏改、知识版图新增「演进方向」行、页脚日期 2026-11-17）

## [2026-11-17] create | 无限心智：从"蒸汽、钢铁"到 AI 时代不被抛弃（对话整理，原话保留）
- Source: 对话内容（无 raw 文件，sources 为空）
- Created: concepts/infinite-mind.md（Ivan Zhao《Steam, Steel, and Infinite Minds》精读+展开：奇迹材料坐标系/无限心智三特性；大模型演进方向=无限心智落地；普通人四条破局——导演思维/外挂团队/真实世界连接/好奇心）
- 出处核实：Notion 官方博客 notion.com/blog/steam-steel-and-infinite-minds-ai（2025-12-22，Co-founder & CEO Ivan Zhao）；"组织的钢铁""水车阶段""佛罗伦萨→超级都市"等隐喻均见原文
- Inline links：思维链→[[narrow-cot-thin-loop]]、ReAct→[[agent-loop]]、多 Agent 编排→[[chatbot-to-agentic-ai]]；文末新增「参见」节
- Updated: index.md (Concepts +1, Total pages: 94)
- Updated: README.md（徽章 94、演进方向行补 [[infinite-mind]]、页脚 94 页）

## [2026-11-17] update | SkillForge 重新识别 + 扩展机制入库
- Source: D:\skillforge 代码与 docs/adr 0011-0013 现场核实（yx 分支 ff973c1，依据 ADR 与代码事实，非逐字收录）
- Created: concepts/extension-mechanism.md（ADR-0011 扩展机制设计：内核边界/双扩展面/三种 hook 语义+否决型/事件协议/会话模型/加载与失败策略/落地状态/被否方案负空间）
- Updated: entities/skillforge.md（架构图补 ext 层、演进表补 ADR-0011 行、新增扩展机制节、参见补链接；修正 frontmatter 误写的 updated 2026-12-19）
- Updated: SCHEMA.md（taxonomy 补 skillforge 标签——实体页此前已在用但未入 taxonomy）
- Updated: index.md (Concepts +1, Total pages: 95)
- Updated: README.md（徽章 95、知识版图新增「扩展机制」行、页脚 95 页）

## [2026-11-17] create | LLM 结构化输出：约束解码与按通道锁死（对话整理）
- Source: 对话内容（无 raw 文件，sources 为空；依据 OpenAI 兼容 API 机制与 skillforge 源码核实，非逐字收录）
- Created: concepts/structured-output.md（四层保证体系；约束解码原理——token 掩码状态机、错误生成前排除；strict schema 要求——全 required/可选字段 type union/语义约束常被忽略/截断是唯一残缺；按输出通道施加约束——tool arguments 机器可读锁死 vs assistant 文本不约束；messages 四角色速记；skillforge 落地现状——response_format 零命中、最划算一步是 _SKILL_TOOLS 开 strict）
- Updated: index.md (Concepts +1, Total pages: 96)
- Updated: README.md（徽章 96、知识版图新增「结构化输出」行、页脚 96 页）

## [2026-11-17] create | SkillForge 架构图（源码核实）
- Source: D:\skillforge yx 分支 ff973c1 源码逐点核实（本会话识别产出，非逐字收录）
- Created: entities/skillforge-architecture.md（分层架构图六层——接入/会话原语/扩展/引擎/记忆/推送 + 外部依赖；技能子进程与技能面图（skills_registry/gate/skill_business 行级可见性/push_back 认领链）；一轮 WS 对话时序；要点一句话分工）
- Updated: entities/skillforge.md（旧"当前架构"ASCII 块已过时，替换为指向 skillforge-architecture 的链接；参见补链接）
- Updated: index.md (Entities +1, Total pages: 97)
- Updated: README.md（徽章 97、知识版图新增「架构总览」行、页脚 97 页）

## [2026-11-17] create | SkillForge 端到端流程（源码核实）
- Source: D:\skillforge yx 分支 ff973c1 源码逐点核实（本会话识别产出，非逐字收录）
- Created: entities/skillforge-flow.md（总览图 + 六阶段拆解：启动/建连认证/一轮对话核心循环/实时推送/用户端事件/CLI 差异；五条关键不变量——身份只来自接入层、上下文按 sid 现取、blocks 同事务认领、gate 只拦 agent 工具路径、错误永不静默吞掉）
- Updated: entities/skillforge.md（max_steps=10 过时值修正为 max_tool_steps 默认 20 可配置，ADR-0010）
- Updated: index.md (Entities +1, Total pages: 98)
- Updated: README.md（徽章 98、架构总览行补 flow 链接、页脚 98 页）

## [2026-12-18] create | SkillForge 技能目录与披露机制（旧版 → 新版）
- Source: D:\skillforge 代码与 git 历史现场核实（main 8260212 / origin/yx 07b6604，依据代码与提交事实，非逐字收录）；真实目录 D:\communicate-skills\skills（22 个技能）实测
- Created: concepts/skill-catalog.md（旧版核心内置 LocalSkills 全量常驻 8367 字符 → 中途 yx 两级 B+（SYSTEM.md/子技能一行短描述/get_system_catalog，19 技能 7975→6067 省 24%，未合入 main）→ 新版 skills_tree 树骨架 + FTS5 BM25 discover_skills，22 技能 1332 字符 -84%；四版对比表；实测边界：中文检索对措辞敏感（查工单/订单统计 0 命中）、logs 产物目录被当树节点、模板默认仍启用 skills_fs）
- Updated: entities/skillforge.md（演进表补 ADR-0012/0013/0015 与 skills_tree 行；「三个内置 Skill 工具」改为旧版/新版两段；扩展机制状态改为已实施；参见补链接）
- Updated: concepts/extension-mechanism.md（落地状态改为 2026-12-07 main：ADR-0012/0013/0015 已实施、extensions/ 仓库根、ADR-0014 扩展面收敛；替换原先「未实施」）
- Updated: entities/skillforge-architecture.md（加 2026-12-18 注：该图基于 11-17 yx 分支，列三处 main 变更并指向 skill-catalog）
- Updated: index.md (Concepts +1, Total pages: 99)
- Updated: README.md（徽章 99、知识版图新增「技能目录」行、页脚日期与页数 99）

## [2026-12-18] update | skill-catalog 重写为更详细易读版
- Source: 同页依据（D:\skillforge 代码与 git 历史核实 + 真实 22 技能目录实测）
- Updated: concepts/skill-catalog.md（新增「0. 先弄懂问题」渐进披露三层与三方案对照表；旧版/中途 B+ / 新版各自拆成「想法→怎么做→实测→结局」；skills_tree 拆成扫描/树骨架/建索引/选技能/工具五步并贴真实 prompt 片段；新增「6. 一句话总结」；事实与数字未变）
- index.md/README.md 页数不变（仍 99 页）
