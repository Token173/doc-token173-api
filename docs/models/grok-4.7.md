# Grok 4.7（`grok-4.7`）

xAI Grok 4 系列当前较高版本，可在 Token173 与 GPT、Claude、Gemini 共用一个 Key、一个入口调用，走 OpenAI 兼容格式。

## 规格

| 项目 | 说明 |
|---|---|
| 模型 ID | `grok-4.7` |
| 协议 | OpenAI 兼容 `/v1/chat/completions` |

价格与上下文以 Token173 控制台模型页当前公示为准。

## 接入示例

```bash
curl https://token173.net/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "grok-4.7",
    "messages": [{"role": "user", "content": "换个角度说说这个观点的问题。"}]
  }'
```

## 注意事项

- 模型 ID 从 `/v1/models` 复制，不要照抄教程手打。
- 流式响应只在收到 `[DONE]` 时结束循环，空 content chunk 跳过而不是中断；可开启 `stream_options: {"include_usage": true}` 获取用量。
- 读超时按任务长度设置，重试上限设 1，避免重复计费。
- 以控制台当前模型列表为准。

## 相关

- 平台官网：https://token173.net
- 接入记录：https://token173.github.io/articles/grok-api-relay-notes/
