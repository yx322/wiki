---
title: LLM 结构化输出：约束解码与按通道锁死
created: 2026-11-17
updated: 2026-11-17
type: concept
tags: [llm, agent, tool-calling, skillforge]
sources: []
confidence: high
---

让大模型稳定输出合规 JSON 的完整手段集：**硬约束打底（约束解码）+ 应用层闭环兜底（校验重试）**，且约束要按输出通道施加——哪里需要机器可读就锁哪里。

## 问题：JSON 输出为什么不可靠

模型的 JSON 和散文是同一个 token 生成过程产出的，没有任何机制强制合法性，三类典型翻车：

1. **语法错**：```json 围栏、前后解释文字、引号没转义 → `json.loads` 直接炸
2. **字段幻觉**：`scirpt` ≠ `script`，schema 里没有的字段凭空出现、必需字段缺失
3. **类型漂移**：要 int 给了字符串 `"5"`

## 四层保证体系

| 层 | 手段 | 保证什么 |
|---|---|---|
| 1. API 硬约束 | `response_format`：json_object / json_schema strict | 语法合法 / 语法+字段+类型 |
| 2. prompt 软约束 | system 给 schema + few-shot + "只输出 JSON" | 概率性引导，无保证 |
| 3. 应用层校验 | pydantic 校验 → 失败把报错原文喂回重试 | 程序永不消费非法数据 |
| 4. 业务兜底 | 重试耗尽走默认值/报错分支 | 流程不断 |

校验闭环要点：**把 ValidationError 原文喂回去**让模型自己修，比笼统"重试"有效得多；剥围栏（正则）和 json_repair 做第一道容错。

```python
class MatchResult(BaseModel):
    code: str
    score: float

for _ in range(2):
    raw = client.chat.completions.create(model=MODEL, messages=messages).choices[0].message.content
    text = re.sub(r"^```(json)?|```$", "", raw.strip(), flags=re.M).strip()
    try:
        return MatchResult.model_validate_json(text)
    except ValidationError as e:
        messages += [{"role": "assistant", "content": raw},
                     {"role": "user", "content": f"输出不合规：{e}\n重新只输出合规 JSON"}]
```

## 约束解码：唯一的生成时保证

strict 模式不是 prompt 求模型，是改了采样过程：

1. 请求时把 JSON Schema **编译成状态机/文法**（required 展开、$ref 解引用）
2. 模型每生成一个 token，**把当前状态下非法的候选 token 概率置零**，再归一化采样
3. 文法走完，产物天然合规——**错误在生成前被排除，不是事后拦截**

本地部署对应物：llama.cpp 的 GBNF grammar、vLLM/SGLang 的 xgrammar、Outlines 库。

两档区别：

| 手段 | 保证合法 JSON | 保证字段/类型 |
|---|---|---|
| `json_object`（JSON 模式） | ✓（语法级） | ✗ |
| `json_schema`（strict） | ✓ | ✓ |

## strict 模式的 schema 要求

- **所有字段必须 `required`**——可选字段用类型并集表达：`{"type": ["string", "null"]}`
- **必须 `additionalProperties: false`**
- 结构性关键字（type/properties/required/enum/items/anyOf/$ref）硬执行；**语义约束（minLength/pattern/format）常被忽略**——值级合法性别指望它，仍需应用层校验（支持范围随版本变，用前查官方文档）
- 递归/复用结构用 `$defs` + `$ref`
- 输出仍是 assistant message 的 content **字符串**，要自己 `json.loads`
- 流式输出下同样合规（每步都在掩码下）；**唯一残缺场景：被 max_tokens 截断**——长输出留够预算
- schema 按 name+schema 缓存编译结果，首次多一次开销

## 按输出通道施加约束

工具循环里模型有两种输出，约束需求完全不同：

| 通道 | 消费者 | 约束 |
|---|---|---|
| **tool_calls 的 arguments** | 代码（json.loads → 按字段取值） | strict 锁死：语法、字段名、类型生成时排除 |
| **assistant 文本回复** | 人 | 不约束——final answer 本来就不该被锁成 JSON |

arguments 严格性的根源：它是程序要执行的**指令**，逐字精确才有意义；没约束时 `scirpt` 字段幻觉、类型漂移全发生在执行期（500、浪费一轮、回填再烧 token）。strict 把这些错误类从生成前消灭，执行期校验只剩语义合法性（task_id 存在吗、code 是有效货号吗）。

两个前提：**模型得真的调工具**（`tool_choice: "auto"` 下可以选择不调直接回话，strict 管不着）；**只保结构不保值**（`score: -999` 这种语义错误 schema 拦不住）。

分工变化：strict 管合法性/字段/类型，typer 管语义，业务 gate 管规则——执行期校验不能撤，但不再操心"参数长什么样"。

## 附：messages 四角色速记

- `system` — 导演，管行为设定
- `user` — 用户说的话
- `assistant` — **模型自己说过的话**（tool_calls 也挂在它身上）
- `tool` — 工具执行结果，回填给模型看

循环每轮 `messages.append(assistant)` + `append(tool)` 把历史装回去——见 [[agent-loop]]。

## skillforge 落地现状（2026-11-17，yx 分支）

- **未实现**：`response_format` / `json_schema` 在源码中零命中，工具参数全靠执行期把关（typer 内省、execute_script 解析、gate）
- **最划算一步**：`_SKILL_TOOLS` 的 function schema 开 `strict: true`——工具参数合法性前移到生成期，改动小且不碰循环逻辑
- **引擎级 response_format 慎开**：全局 json_schema 会锁死 final answer、与工具循环打架；合理形态是 per-request/按技能可选
- 技能脚本内部调 LLM 输出 JSON 属应用层自决（程序近约束 + 校验闭环），与引擎无关

## 参见

- [[agent-loop]] — messages 数组不变量与循环回填
- [[skillforge]] — 工具循环的宿主
- [[skill-form-param-collection]] — 参数收集的另一条路：绕过 LLM 用表单
- [[skill-direct-invocation]] — 确定性操作绕过 LLM
