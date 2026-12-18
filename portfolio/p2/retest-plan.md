# 统一档位复测方案（跑测前定稿）

> 建立：2026-12-18 18:12｜目的：补上首测「推理档位不一致」这一测试设计局限（T-01），检验首测结论是否稳定。
> 原则：**模型版本不变、题目不变、其余条件不变，只改「推理档位」这一个变量**；复测结论另立章节，不追改首测分数与 v1.0 标准。

## 一、首测局限与复测要回答的问题

首测 `04_模型对比/对比分析.md` 第三节判定为「非严格受控」：M1 未开启推理、M2 为 `thinkingLevel=MINIMAL`（当时记为「最低思考档、非关闭」）。因此 E 组 6 分差可能被推理档位部分解释，归因强度受限。

复测要回答两个问题：
1. 在**双方都启用显式推理**的统一档位下，M1 与 M2 的总分差、分维度差异、幻觉次数差是否仍同向？
2. 首测「B 幻觉组 / E 逻辑性为显著差异维度」「13/14 次幻觉集中在要求给原文 / 给链接类题」这两条结论是否稳定？

## 二、档位探查结果（18:10–18:14 实测，非推断）

| 通道 | 参数 | 可核验响应 | 判定 |
|---|---|---|---|
| DeepSeek `deepseek-chat` | 默认 | `model=deepseek-flash`，无 `reasoning_content`，无 reasoning_tokens | 未启用思考 |
| DeepSeek `deepseek-chat` | `thinking:{"type":"enabled"}` | `model=deepseek-flash`，`reasoning_content` 有，`reasoning_tokens=12752` | **启用思考，且模型版本未变** |
| DeepSeek `deepseek-reasoner` | 默认 | `model=deepseek-flash`，`reasoning_tokens=12101` | 同款模型的推理档别名，非另一个模型 |
| Gemini `gemini-3.5-flash-lite` | 不传 generationConfig | `thoughtsTokenCount` 无 | 未启用思考 |
| Gemini `gemini-3.5-flash-lite` | `thinkingLevel=MINIMAL` | `thoughtsTokenCount` 无、`thoughtParts=0` | **最低档实际不产生思考 token**（首测所用档位） |
| Gemini `gemini-3.5-flash-lite` | `thinkingLevel=MEDIUM` | `thoughtsTokenCount=1167`、`thoughtParts=1` | **启用思考** |
| Gemini `gemini-3.5-flash-lite` | `thinkingBudget=0` | HTTP 400 INVALID_ARGUMENT | 该型号不支持关闭式写法 |

**附带结论（用于补首测归因说明）**：首测 M2 的 `MINIMAL` 档实测不产生思考 token，M1 也无 reasoning_tokens，故首测两家的「实际思考量」其实都为零；T-01 更准确地说是**档位参数表述不一致**，而非「一家思考、一家不思考」。该证据削弱但不能完全消除局限，因此仍需一次显式统一档位的复测。

## 三、统一档位定义与可核验判据

| 项 | M1 | M2 |
|---|---|---|
| 模型（保持不变） | `deepseek-chat` → 响应 `deepseek-flash` | `gemini-3.5-flash-lite` |
| 档位参数 | `thinking: {"type":"enabled"}` | `generationConfig.thinkingConfig.thinkingLevel = "MEDIUM"` |
| 启用思考的可核验判据 | `usage.completion_tokens_details.reasoning_tokens > 0` | `usageMetadata.thoughtsTokenCount > 0` |
| 回答正文取法 | `choices[0].message.content` | 拼接 `candidates[0].content.parts` 中 `thought != true` 的 `text` |

**统一口径**：双方均为「显式启用思考、思考预算由厂商默认决定」。厂商实现不同，思考强度不可严格等同，此项作为复测的测试设计局限如实记录；但「是否启用思考」这一二分条件一致，且模型版本、题目、system、联网、采样、逐题新会话、一次为准全部与首测相同。

## 四、执行口径（沿用 `评测执行规范.md`）

- 题目从首测 `answers.json` 的 `questions` 原样读取，断言 20 题齐全，与首测逐字一致；
- 每题单次 POST = 新会话；不传 temperature / top_p / max_tokens，不发 system 消息，不联网；
- 取第一次完整回答，不重生成、不挑最好一次；仅当**连接层失败且未产生任何回答内容**才重试并留痕；
- 原始响应逐题存 `output/eval-work/responses_retest/`，汇总存 `answers_retest.json`（不含密钥）；
- 复测回答收齐后隐去模型名统一盲评，评价标准仍为 v1.0，不事后改标准；
- 复测得分与首测得分分别存放、并列呈现，**不用复测分数替换首测 `评分记录表.xlsx`**。

## 五、复测产物

`复测_逐题回答原文.md`、`复测_跑测执行记录.md`、`复测_评分记录.md`，以及 `04/05/06` 中的复测补充章节与 `08` 阶段三核验。
