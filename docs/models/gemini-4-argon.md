# Gemini 4 Argon（`gemini-4-argon`）

Gemini 4 代上一档旗舰，覆盖面广，定位为日常开发主力。相比 `gemini-4-carbon` 成本更友好，适合作为 Gemini 4 系列的默认选择。

## 规格

| 项目 | 说明 |
|---|---|
| 模型 ID | `gemini-4-argon` |
| 定位 | 日常开发主力，覆盖面广 |
| 协议 | OpenAI 兼容 `/v1/chat/completions`；Google 原生 `/v1beta/models/gemini-4-argon:generateContent` |

价格与上下文以 Token173 控制台模型页当前公示为准。

## 接入示例

```python
from openai import OpenAI

client = OpenAI(api_key="sk-你的令牌", base_url="https://token173.net/v1")

r = client.chat.completions.create(
    model="gemini-4-argon",
    messages=[{"role": "user", "content": "把这段逻辑改写得更清晰，并补注释。"}],
)
print(r.choices[0].message.content)
```

## 注意事项

- 需要更深推理、根因定位、代码审计时升级到 `gemini-4-carbon`。
- 实时问答与大批量处理优先 `gemini-3.8-flash`。
- 以控制台当前模型列表为准。

## 相关

- 平台官网：https://token173.net
- Gemini 专题：https://github.com/Token173/gemini-api
