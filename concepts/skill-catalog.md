---
title: SkillForge 技能目录与披露机制（旧版 → 新版）
created: 2026-12-18
updated: 2026-12-18
type: concept
tags: [agent, skillforge, tool-calling, fulltext-search]
sources: []
confidence: high
---

SkillForge 里「模型怎么知道自己有哪些技能、怎么挑出要用的那个」这件事改过三版。本页先把问题讲清楚，再按**旧版 → 中途方案 → 新版**逐版说明做法与实测差异。依据 2026-12-18 对 `D:\skillforge` 的代码与 git 历史核实（main `8260212`，origin/yx `07b6604`），并在真实技能目录 `D:\communicate-skills\skills`（22 个技能）上实测；非逐字收录。

## 0. 先弄懂问题：技能目录难在哪

模型本身不知道「我有哪些技能」。每一轮对话前，框架要把技能清单写进 system prompt 告诉它。而 system prompt 每轮都重发给模型，于是：

- **写进去的每个字都按轮次付费**（token 钱 + 首字延迟），还挤占上下文窗口；
- 但**只给名字也不行**：模型不知道这个技能干什么，没法选；**给完整描述最稳**，但最贵；
- 技能正文（`SKILL.md` 里的使用说明）动辄几千字，绝不能常驻，要**选中了再读**——这就是渐进披露：

```text
第 0 层（常驻）  技能目录：名字 + 描述             ← 本页讲的就是这一层怎么设计
第 1 层（按需）  选中后读 SKILL.md 正文
第 2 层（按需）  再读 references/ 和 scripts/ 里指定的文件
```

三版方案的差别，本质是第 0 层「目录」长什么样、模型怎么从目录里找到对的那个技能：

| 方案 | 第 0 层常驻什么 | 模型怎么找技能 |
|---|---|---|
| 旧版 | 每个技能的完整描述 + 脚本/引用清单 | 读完全部描述自己挑 |
| 中途 B+ | 系统组 + 每个子技能一行短描述 | 读一行短描述，不够再展开 |
| 新版 skills_tree | 树骨架：分支带描述、**叶子只有名字** | 用关键词搜描述（BM25），再加载正文 |

衡量贵不贵用**系统提示片段字符数**：同一个 22 个真实技能的目录，四版分别是 8367 / 6067（19 技能）/ 8367 / 1332 字符。

## 1. 旧版：全部描述常驻（2026-12-07 之前，核心内置）

**怎么做**

- 扫描 `skills/` 下一层目录，每个含 `SKILL.md` 的目录算一个技能（平铺，无分组）。
- 系统提示里每个技能渲染一个 `<skill>` 块，把 `name`、完整 `description`、`scripts` 清单、`references` 清单全写进去。
- 三个工具的 schema 写死在引擎 `src/skillforge/engine/skill.py` 的 `_SKILL_TOOLS` 里：`get_skill_instructions`、`get_skill_reference`、`run_skill_script`；任务门禁（gate）也写在引擎里——执行脚本前查「该技能有没有未完成任务」。
- 模型流程：读完所有描述 → 判断用哪个 → 调 `get_skill_instructions(名字)` 拿正文 → 需要就跑脚本。

```text
<skills_system>
  ...使用规则...
  <skill>
    <name>search-workorder</name>
    <description>NL-to-SQL ASW2 工单查询技能。直连 ASW MySQL 从库……（几百字）</description>
    <scripts>run.py</scripts>
    <references>schema.md</references>
  </skill>
  <skill>……下一个技能，同样的块……</skill>
  ……22 个技能 22 块，全在 prompt 里……
</skills_system>
```

**为什么改**：最直白、不会漏选，但常驻成本随「技能数 × 描述长度」线性上涨。实测 22 个真实技能：整个系统提示片段 **8367 字符**（含规则文字），大头全是描述。技能涨到几十个、描述再长一点，prompt 就压不住了。

## 2. 中途方案：两级目录 B+（2026-12-04，origin/yx 分支，未合入 main）

**想法**：技能多了自然会按系统分组（询价系统、售后……）。那就把目录结构本身当成分组信息用起来。

```text
skills/
├── 询价系统/
│   ├── SYSTEM.md          # 组描述 + 系统级使用说明（可选）
│   ├── 选款/SKILL.md      # 子技能，结构和平铺技能一样
│   └── 报价/SKILL.md
└── weather/SKILL.md       # 独立技能，行为与旧版一致
```

**怎么做（方案 B+）**

- **常驻**：每个系统组写「组名 + 组描述 + 每个子技能一行短描述」，不带 scripts / references 清单。
- **按需**：选中子技能后 `get_skill_instructions(子技能名)` 读正文。
- **兜底**：一行描述区分不开时，调 `get_system_catalog(系统名)`，返回系统说明正文 + 子技能完整描述；在 `skill.load` 上多开一个 `kind="catalog"`。
- **约束**：
  - 全树技能名（含系统名）重复 → 扫描阶段直接 `ValueError`，启动失败（fail fast）；
  - 系统组不可执行：`reference` / `source` / `execute` 一律 `SkillNotFound`，只放行 `instructions` 和 `catalog`；
  - `SKILL.md` frontmatter 的 `system` 字段可覆盖归属或声明多归属。
- **架构**：按 ADR-0012 先迁到内置扩展 `src/skillforge/builtin/skills_fs/`，走四个 provider hook（`skill.catalog` / `select` / `load` / `execute`）。提交链 `22cc392 → b87d1ff → c4e79ce → 07b6604`。

**实测**：19 个技能，平铺 7975 字符 → 收进一个系统组 6067 字符，**只省 24%**。省掉的是 `<scripts>`/`<references>` 和块结构；子技能的一行短描述其实仍是完整 description（合计 2646 字符，最长 273），这才是大头——所以 B+ 收益有限。

**结局**：没进 main。main 从 `12bed52` 之后走了另一条线（见第 3 节）；`SYSTEM.md`、`get_system_catalog`、两级代码在 main 全仓 0 命中，整套保留在 `origin/yx`。

## 3. 新版：树骨架 + 搜索（2026-12-07，main）

提交链 `7e1dd97 → 68ad26a → … → 1c8b170 → 8260212`。有两个思想变化：

### 变化一：核心不再管工具和提示词

- 旧版引擎写死 `_SKILL_TOOLS` 和 skill 提示词；新版**全删**，核心一个工具 schema 都不内置。
- 扩展通过 `llm.tools` 返回 `ToolSpec`（name / description / parameters / handler / uses_quota），通过 `llm.system_prompt` 返回提示词片段；引擎只做两件事：把工具 schema 合并给 LLM、按 `uses_quota` 决定哪些工具消耗工具轮次配额。
- 任务门禁也搬出引擎，归 memory 扩展：`skill.execute` 前 `dispatch_first("memory.task.gate")`，只拦 LLM 工具路径，HTTP / WS 直调绕过。
- 扩展从 `src/skillforge/builtin/` 搬到仓库根 `extensions/`（`skills_fs`、`skills_tree`、`memory_pg`、`history`、`auth`），启用只看 `[extensions] enabled`（模板默认 `["skills_fs", "memory_pg", "history", "auth"]`）。记忆归 `memory_pg`（核心只认 `memory.open` 句柄，ADR-0015）、认证归 `auth`（`auth.authenticate` 链）、会话元数据与软删除归 `history`。
- `skill.select` / `skill.load` 还注册在 provider hook 表里，但核心已无调用点。

### 变化二：两个互斥的 skill provider

`[extensions] enabled` 里二选一，不能同时开：

**skills_fs（默认启用）**：和旧版一样平铺，只是三个工具改由扩展通过 `llm.tools` 提供。

**skills_tree（新）**：把「描述常驻」换成「名字常驻 + 描述进搜索索引」。分五步：

1. **扫描（启动时一次）**：递归整个目录树（默认最多 8 层，跳过 `.git`/`node_modules`/`.venv` 等）；每个目录都是树节点，有 `SKILL.md` 的才是技能节点——有子节点的是分支，没有的是叶子。分组目录可以没有 `SKILL.md`。
2. **常驻 prompt = 树骨架**：分支节点写 `名字 — description（截断 240 字）`；**叶子节点只写名字，不写描述**：

```text
## Available Skills (23 nodes, 22 leaves)
- approval-analysis
- chat-summary
- ...
- order-analytics — 订单数据统计与分析（nl-to-sql）。用于：订单量/销售额统计、趋势分析……
  - logs
    - order-analytics.log
- points-query
- search-workorder
...
```

3. **建索引**：每个叶子的 name / label / description 写进本地 SQLite FTS5 表（`tokenize='trigram'`，路径 `.skillforge/skills_index.sqlite3`）；每次启动 `DELETE` + 全量重建；建索引或查询失败退化成内存子串匹配。启动只建一次，运行期不热重载——改技能要重启。
4. **模型选技能**：先调 `discover_skills(query)`（BM25 排序，默认返回 8 个候选，描述截断 500 字）→ 看候选挑一个 → `get_skill_instructions(skill_name)` 读正文 → `run_skill_script` 执行。
5. **工具 4 个**：`discover_skills` + 旧三件套；只有 `run_skill_script` 计配额。技能标识是树路径（如 `frontend/react`），叶名唯一时可用短名 `react`，同名叶子报歧义并给候选。

**为什么省**：常驻里只剩名字，描述全部按需搜。同一真实目录实测：skills_fs 8367 字符 → skills_tree **1332 字符（-84%）**。

> 数据流不是全局变量：扩展 `register(api)` 时建 `SkillsTreeProvider` 实例 → `build()` 扫目录、建索引、缓存骨架字符串 → hook 闭包持有这个实例；每轮核心调 `llm.system_prompt` 拿到的就是实例里缓存的字符串。

## 4. 四版对比

| 维度 | 旧版（核心内置） | 中途 B+（yx，未合入） | 新版 skills_fs | 新版 skills_tree |
|---|---|---|---|---|
| 代码位置 | `engine/skill.py` | `builtin/skills_fs/` | `extensions/skills_fs/` | `extensions/skills_tree/` |
| 工具 schema 谁给 | 引擎 `_SKILL_TOOLS` | 引擎 4 个（+`get_system_catalog`） | 扩展 `llm.tools` 3 个 | 扩展 `llm.tools` 4 个（+`discover_skills`） |
| 常驻内容 | 每技能完整描述+脚本+引用 | 系统组 + 子技能一行短描述 | 同旧版 | 树骨架：分支描述 + 叶名 |
| 怎么选技能 | 看全部描述 | 看子技能一行描述 | 看全部描述 | BM25 搜叶描述 |
| 实测 prompt | 8367 字符（22 技能） | 7975→6067（19 技能，-24%） | 8367 字符 | 1332 字符（-84%） |
| 状态 | 已删除 | `origin/yx`，未合入 | main 默认 | main 可选，互斥 |

## 5. 实测发现的边界（2026-12-18，真实 22 个业务技能）

1. **中文搜索看措辞**：描述里写「工单查询」时，搜 `工单`、`工单查询`、`工单列表` 都能中；搜 `查工单` → 0 个，搜 `订单统计` → 0 个（描述原文是「订单数据统计与分析」）。
   原因：FTS5 `trigram` 要文本里出现**连续 3 个字**；查询词不足 3 字或 FTS 落空时的内存兜底，又把整段中文当成一个词去 `count`。没有分词、没有同义扩展——换个说法就落空，模型只能拿 prompt 里的叶名猜。
2. **运行时产物目录被当成树节点**：`order-analytics/logs/order-analytics.log/`（存 jsonl 的日志目录）出现在 prompt（`- logs` / `- order-analytics.log`）和 `skill.catalog` 里，22 个叶子混进 1 个假叶；搜 `物流`、`work order` 还把它排进候选。默认 prune 只有 `.git/.hg/.svn/.venv/venv/node_modules/__pycache__/.mypy_cache/.pytest_cache/.ruff_cache/dist/build/target`，不含 `logs` / `assets`。
3. **默认还没切到 skills_tree**：模板配置 `enabled = ["skills_fs", "memory_pg", "history", "auth"]`，要用树骨架得手动改。

## 6. 一句话总结

- **旧版**：全部描述写进 prompt，模型自己看——简单可靠，但钱和上下文随技能数线性涨。
- **中途 B+**：按系统分组，只常驻子技能一行短描述——省 24%，收益有限，且没合进 main。
- **新版 skills_tree**：prompt 里只放树和名字，描述塞进 SQLite 全文索引，模型先搜再读——省 84%，代价是「搜索词要碰得上描述措辞」。

## 参见

- [[skillforge]] — 实体页与架构演进
- [[extension-mechanism]] — 扩展机制（扩展从 builtin 搬到仓库根、llm.tools 工具面）
- [[skill-vs-framework]] — 编排智能放模型还是放代码的天平；技能目录越薄越依赖模型能力
- [[agent-loop]] — 引擎 while 工具循环（工具现由扩展提供）
- [[bm25]] — FTS5 BM25 相关性排序
- [[emergent-skill]] — 技能从使用中长出来的演进方向
