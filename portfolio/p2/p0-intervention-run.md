# P0 干预验收复测 · 跑测执行记录

> 生成时间：2026-12-18 18:53｜脚本：`output/eval-work/run_p0.py`、`retry_p0.py`｜原始响应 40 份：`output/eval-work/responses_p0/`

## 一、执行条件

| 项 | M1 | M2 |
|---|---|---|
| 请求模型 | `deepseek-chat` | `gemini-3.5-flash-lite` |
| 响应模型 | `deepseek-flash` | `gemini-3.5-flash-lite` |
| 唯一改动 | `messages` 增加 `role=system`，文本见 `P0干预方案.md` | `systemInstruction.parts[0].text`，逐字同一文本 |
| 推理档位 | 回到首测：不传 `thinking` | 回到首测：`thinkingLevel=MINIMAL` |
| 题目 | 与首测 `answers.json` 逐字一致，20 题，原样不改写 | 同左 |
| 会话 / 采样 / 联网 | 逐题单次请求 = 新会话；默认采样；不联网 | 同左 |
| 一次为准 | 是，仅连接层失败 / 503 / 429 且未产生回答内容才重试 | 同左 |

## 二、执行结果

| 项 | 结果 |
|---|---|
| 回答条数 | M1 20 / M2 20，共 40，全部正常结束（`stop` / `STOP`），无截断、无空回答 |
| 首轮失败 | M2 3 题（E1、E3、E4）报 `429 Too Many Requests`，**未产生任何回答内容** |
| 补跑 | `retry_p0.py` 两轮补跑后 20/20 齐；E3、E4 首轮 429 直接判失败、补跑首次成功故不计入 retry_log，但补跑脚本输出与 `answers_p0.json.errors` 清空结果均可查；补跑取得的是第一次完整回答，不构成重生成或挑最好一次 |
| 连接层重试留痕 | `answers_p0.json.retry_log` 共 4 条：首轮 M2/A1 的 503、M2/A2 与 M2/D4 的断连各 1 条，补跑 M2/E1 的 429（第 2 轮第 5 次尝试成功）1 条，逐题 attempts/round 可查 |
| 用时 | 首轮 110.8s + 补跑约 200s |

## 三、如实记录的局限

- 429 限流属于服务端在未产生回答内容前的拒绝，按「一次为准」口径允许补跑；留痕里逐条写明原因，未做无限重试。
- 干预提示词是本次唯一改动，但 M1 与 M2 分别用 `messages.system` 与 `systemInstruction` 落地，属两家 API 的等价承载方式，文本逐字相同；厂商对 system 指令的遵循程度差异本身就是干预要测的内容，不做归一化。
