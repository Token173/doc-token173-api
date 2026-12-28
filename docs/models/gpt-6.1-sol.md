# GPT-6.1 Sol（`gpt-6.1-sol`）

OpenAI 2027-09-29 发布的上一代近身旗舰，价格约为 GPT-6 Astra 的五分之一，发布时主打「中档价格拿旗舰分数」。当前定位为中档/中高档备选，日常主力优先 `gpt-6.2-sol`。

## 规格与价格

| 项目 | 数值 |
|---|---|
| 模型 ID | `gpt-6.1-sol` |
| 输入 / 缓存输入 / 输出（每百万 token） | $2 / $0.10 / $10 |
| 上下文 / 最大输出 | 约 105 万 token / 约 13 万 token |
| 知识截止 | 2027-04-30 |

## 能力要点（OpenAI 公布口径）

- DeepSWE v1.1：与 GPT-6 Astra 持平，成本约五分之一。
- OSWorld 2.0：最大推理档比 GPT-6 Sol 高 7 个百分点，离 Astra 差 2.1 个百分点，成本约七分之一。
- Terminal-Bench Science 0.1：每任务 $5.47（对比 Opus 5.5 的 $23.21）。
- 低推理档含事实错误的回答占比从 11.4% 降到 7.7%。

## 接入示例

```bash
curl https://token173.net/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.1-sol",
    "messages": [{"role": "user", "content": "解释这段并发代码的竞态风险。"}]
  }'
```

## 注意事项

- ID 是点号：`gpt-6.1-sol`，不要写成 `gpt-6-1-sol`。
- 超过 272K 输入会进入长上下文更高档费率，估成本时单独算。
- 以控制台当前模型列表为准。

## 相关

- 平台官网：https://token173.net
- GPT 专题：https://github.com/Token173/gpt-api
