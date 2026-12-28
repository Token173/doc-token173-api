# Grok 4.5（`grok-4.5`）

xAI Grok 4 系列较早版本，可作为 `grok-4.7` 的对照或降级型号，接入方式与 OpenAI 兼容接口一致。

## 规格

| 项目 | 说明 |
|---|---|
| 模型 ID | `grok-4.5` |
| 协议 | OpenAI 兼容 `/v1/chat/completions` |

价格与上下文以 Token173 控制台模型页当前公示为准。

## 接入示例

```python
from openai import OpenAI

client = OpenAI(api_key="sk-你的令牌", base_url="https://token173.net/v1")

r = client.chat.completions.create(
    model="grok-4.5",
    messages=[{"role": "user", "content": "把这段话改成更口语化的表达。"}],
)
print(r.choices[0].message.content)
```

## 注意事项

- 同一批样本做 A/B 时固定参数与链路，只改 model 字段。
- 新项目优先评估 `grok-4.7`。
- 以控制台当前模型列表为准。

## 相关

- 平台官网：https://token173.net
- Grok 4.7：https://github.com/Token173/doc-token173-api/blob/main/docs/models/grok-4.7.md
