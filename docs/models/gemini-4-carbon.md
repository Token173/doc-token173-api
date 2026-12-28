# Gemini 4 Carbon（`gemini-4-carbon`）

Gemini 4 代旗舰档，在 Token173 模型清单中定位为「最强一档」，适合长任务、根因定位、代码审计。单价相对高、长任务耗 token 多，建议只把硬任务放进来。

## 规格

| 项目 | 说明 |
|---|---|
| 模型 ID | `gemini-4-carbon` |
| 定位 | 旗舰档：长任务、根因定位、代码审计 |
| 协议 | OpenAI 兼容 `/v1/chat/completions`；Google 原生 `/v1beta/models/gemini-4-carbon:generateContent` |

价格与上下文以 Token173 控制台模型页当前公示为准。

## 接入示例

OpenAI 兼容：

```bash
curl https://token173.net/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-4-carbon",
    "messages": [{"role": "user", "content": "审计这个仓库的并发安全问题。"}]
  }'
```

Google 原生协议：

```bash
curl https://token173.net/v1beta/models/gemini-4-carbon:generateContent \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: sk-你的令牌" \
  -d '{"contents":[{"parts":[{"text":"解释这个报错的根因"}]}]}'
```

## 注意事项

- 原生协议的 `contents` 结构与 OpenAI 的 `messages` 不同，别混用。
- 单价高，批量/高频任务优先考虑 `gemini-4-argon` 或 `gemini-3.8-flash`。
- 多模态传图：兼容格式用 `image_url`，原生协议用 `inline_data`。
- 以控制台当前模型列表为准。

## 相关

- 平台官网：https://token173.net
- Gemini 专题：https://github.com/Token173/gemini-api
- Gemini 4 Carbon 专仓：https://github.com/Token173/gemini-4-carbon
