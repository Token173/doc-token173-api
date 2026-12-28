# GPT-6.1 Terra（`gpt-6.1-terra`）

OpenAI 2026-10-26 发布的视觉理解 + 电脑操作 + 写作模型，走高频、低单价路线，单价是 6.1 Sol 的一半。官方速度比 GPT-6 Astra 和 6.1 Sol 快三倍以上，适合批量流水线里的轻档任务。

## 规格与价格

| 项目 | 数值 |
|---|---|
| 模型 ID | `gpt-6.1-terra` |
| 输入 / 缓存输入 / 输出（每百万 token） | $1 / $0.05 / $5 |
| 上下文 / 最大输出 | 约 105 万 token / 约 13 万 token |
| 知识截止 | 2026-06-01 |

## 能力要点（OpenAI 公布口径）

- Agents' Last Exam 中等档：比 GPT-5.6 Terra 高 15 个百分点，成本约三分之一；官方称该档位可与 GPT-6 Astra 打平。
- 速度：比 GPT-6 Astra 和 6.1 Sol 快三倍以上。
- Terminal-Bench 4.0：最大推理档 50.3%（GPT-5.6 Terra 为 21.5%）。
- 诱导错误提示集：低档错误率 53.6% → 16.7%，最大档 4.3%。
- 短板明确：最复杂的编程和长链推理建议交给 `gpt-6.1-sol` / `gpt-6.3-astra`。

## 典型用途

分类、抽取、格式化、批量改写、带图的表单与截图理解、电脑操作执行层。

## 接入示例

```bash
curl https://token173.net/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.1-terra",
    "messages": [{"role": "user", "content": "把这张截图里的表格提取成 JSON。"}]
  }'
```

## 注意事项

- 单价低，但别让它做重活：连续两次格式不合规或涉及多步判断时升档。
- ID 为 `gpt-6.1-terra`，从 `/v1/models` 复制。
- 以控制台当前模型列表为准。

## 相关

- 平台官网：https://token173.net
- GPT 专题：https://github.com/Token173/gpt-api
