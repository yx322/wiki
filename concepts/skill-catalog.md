---
title: SkillForge 技能目录与披露机制（旧版 → 新版）
created: 2026-12-18
updated: 2026-12-18
type: concept
tags: [agent, skillforge, tool-calling, fulltext-search]
sources: []
confidence: high
---

SkillForge 里「模型怎么知道自己有哪些技能、按需再读正文」这件事改了三次。本页按**旧版 → 中途方案 → 新版**写清楚每一版怎么做、实测差多少、哪版在哪个分支。依据 2026-12-18 对 `D:\skillforge` 的代码与 git 历史核实（main `8260212`，origin/yx `07b6604`），非逐字收录。

## 一、旧版（2026-12-07 之前，核心内置）

- **位置**：`src/skillforge/engine/skill.py` 的 `LocalSkills` + `_build_skill_snippet`；注册表由 `core.py` 初始化
- **披露**：系统提示 `<skills_system>` 里每个技能一个 `<skill>` 块——`<name>`、完整 `<description>`、`<scripts>` 清单、`<references>` 清单，**全量常驻** system prompt
- **工具**：3 个写死在引擎 `_SKILL_TOOLS` 里的工具：`get_skill_instructions` / `get_skill_reference` / `run_skill_script`；任务 gate 在引擎 `_skill_script` 里查
- **特征**：无分组、无检索；「技能数 × 描述长度」就是固定常驻成本
- **实测口径**（同一份扁平渲染结构，当前 `skills_fs` 平铺、22 个真实技能）：系统提示 **8367 字符**

```text
<skills_system>
  ...规则文字...
  <skill>
    <name>search-workorder</name>
    <description>（完整描述，几百字）</description>
    <scripts>run.py</scripts>
    <references>...</references>
  </skill>
  ...每个技能一块，全部常驻...
</skills_system>
```

## 二、中途方案：两级目录 B+（2026-12-04，origin/yx，未合入 main）

- **方案文档**：`docs/plans/2026-12-04-system-catalog.md`；提交链 `22cc392 → b87d1ff → c4e79ce → 07b6604`（yx 分支）
- **目录约定**：`skills/<系统组>/{SYSTEM.md, 子技能/SKILL.md}`；`SKILL.md` frontmatter 的 `system` 可覆盖归属或声明多归属；全树技能名（含系统名）重复则启动期 `ValueError`（fail fast）
- **披露（方案 B+）**：system prompt 常驻「系统组名 + 组描述 + 每个子技能一行短描述」，不带 scripts / references；完整正文按需 `get_skill_instructions`；一行描述不够区分时 `get_system_catalog(system_name)` 兜底（返回 SYSTEM.md 正文 + 子技能完整描述）
- **组的可调用面**：只放行 `instructions` / `catalog`；`reference` / `source` / `execute` 一律 `SkillNotFound`（组不是可执行技能），校验只在 provider 一处
- **实测收益**：19 个技能，平铺 7975 字符 → 收进一个系统组 6067 字符，**省 24%**——省的是 `<scripts>`/`<references>` 和块结构，子技能 description 仍全量常驻（2646 字符，最长 273），所以省得有限
- **结局**：main 从 `12bed52` 走了另一条线（extensions/ + skills_tree），这套在 main 上已不存在（`SYSTEM.md` / `get_system_catalog` / 两级代码全仓 0 命中），仍保留在 `origin/yx`

## 三、新版（2026-12-07，main）

提交链 `7e1dd97 → 68ad26a → ... → 1c8b170 → 8260212`。

### 1. 扩展搬出核心

`src/skillforge/builtin/` 取消，扩展移到仓库根 `extensions/`：`skills_fs`、`skills_tree`、`memory_pg`、`history`、`auth`。启用只看 `[extensions] enabled`（模板默认 `["skills_fs", "memory_pg", "history", "auth"]`）。记忆归 `memory_pg`（ADR-0015），核心只认 `memory.open` 句柄；认证归 `auth`（`auth.authenticate` 链）；会话元数据与软删除归 `history`。

### 2. 核心不再认识工具与提示词

- 引擎里的 `_SKILL_TOOLS` 删除；核心不再内置任何工具 schema、不再拼 skill 提示词
- 扩展通过 `llm.tools` 返回 `ToolSpec`（name / description / parameters / handler / uses_quota），经 `llm.system_prompt` 返回提示词片段，引擎只负责合并 schema、按 `uses_quota` 计工具轮次
- `skill.select` / `skill.load` 仍注册在 provider hook 表里，但核心已无调用点
- 任务 gate 移交 memory 扩展：`skill.execute` 执行前 `dispatch_first("memory.task.gate")`，仅 LLM 工具路径受限，HTTP / WS 直调绕过

### 3. 两个互斥的 skill provider（enabled 里选一个）

| | skills_fs（默认） | skills_tree（新） |
|---|---|---|
| 目录 | 平铺，一层技能目录 | 任意层级树，目录即节点，有 `SKILL.md` 的节点才有 SkillSpec |
| 常驻内容 | 每技能完整 description + scripts + references | 树骨架：分支节点带 description（截断 240），**叶节点只放名字** |
| 工具 | 3 个 | 4 个：`discover_skills` + 原三件套 |
| 选技能 | 看常驻描述 | 先 `discover_skills(query)` BM25 粗筛（默认 top_k=8，描述截断 500），再 `get_skill_instructions` |
| 技能标识 | 目录名 | 树路径（`frontend/react`）；叶名唯一时可用短名，重名报歧义并给候选 |
| 实测 prompt（22 技能） | 8367 字符 | **1332 字符（-84%）** |

`skills_tree` 的检索：叶节点描述写进本地 SQLite FTS5（`tokenize='trigram'`），查询按 ASCII 词或中文三元组切分；索引每次启动 `DELETE` + 全量重建，路径 `.skillforge/skills_index.sqlite3`；建索引或查询失败退化为内存子串匹配。数据流不是全局变量：`register(api)` 建 `SkillsTreeProvider` 实例 → `build()` 扫描 / 建索引 / 缓存骨架字符串 → hook 闭包持有实例；运行期不热重载，改技能要重启。

## 四、四版对比

| 维度 | 旧版（核心内置） | 中途 B+（yx，未合入） | 新版 skills_fs | 新版 skills_tree |
|---|---|---|---|---|
| 代码位置 | `engine/skill.py` | `builtin/skills_fs/` | `extensions/skills_fs/` | `extensions/skills_tree/` |
| 工具 schema 谁给 | 引擎 `_SKILL_TOOLS` | 引擎 4 个（+`get_system_catalog`） | 扩展 `llm.tools`（3 个） | 扩展 `llm.tools`（4 个） |
| 常驻内容 | 每技能完整描述+脚本+引用 | 系统组 + 子技能一行短描述 | 同旧版 | 树骨架：分支描述+叶名 |
| 怎么选技能 | 看全部描述 | 看子技能一行描述 | 看全部描述 | BM25 搜叶描述 |
| 实测 prompt | 8367 字符（22 技能） | 7975→6067（19 技能，-24%） | 8367 字符 | 1332 字符（-84%） |
| 状态 | 已删除 | `origin/yx`，未合入 | main 默认 | main 可选，互斥 |

## 五、实测发现的边界（2026-12-18，真实 22 个业务技能）

1. **中文检索对措辞敏感**：`工单` → 3 个、`工单查询` → 2 个、`工单列表` → 1 个；但 `查工单` → 0、`订单统计` → 0（描述写的是「订单数据统计与分析」）。原因：FTS5 trigram 要连续 3 字精确匹配；查询无词元（如 2 字）或命中为空时的内存兜底又把整段中文当一个词做 `count`，没有分词 / 同义扩展。换个说法就落空，只能拿 prompt 里的叶名猜。
2. **运行时产物目录被当成树节点**：`order-analytics/logs/order-analytics.log/`（存 jsonl 的日志目录）出现在 prompt（`- logs` / `- order-analytics.log`）和 `skill.catalog` 里，22 个叶节点混进 1 个假叶；搜 `物流`、`work order` 还会把它排进候选。默认 prune 只有 `.git/.hg/.svn/.venv/venv/node_modules/__pycache__/.mypy_cache/.pytest_cache/.ruff_cache/dist/build/target`，不含 `logs` / `assets`。
3. **默认仍未切到 skills_tree**：模板 `config.toml` 的 `enabled` 还是 `skills_fs`，两者互斥，要手动改配置切换。

## 参见

- [[skillforge]] — 实体页与架构演进
- [[extension-mechanism]] — 扩展机制（扩展从 builtin 搬到仓库根）
- [[skill-vs-framework]] — 编排智能放模型还是放代码的天平；技能目录越薄越依赖模型能力
- [[agent-loop]] — 引擎 while 工具循环（工具现由扩展提供）
- [[bm25]] — FTS5 BM25 相关性排序
- [[emergent-skill]] — 技能从使用中长出来的演进方向
