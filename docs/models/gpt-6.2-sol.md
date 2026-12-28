# GPT-6.2 Sol（`gpt-6.2-sol`）

OpenAI 2027-11-17 发布的日常主力模型，中档价格（与 6.1 Sol 同价）去覆盖编码、多步业务流和 Agent 后台请求。价格档位稳定的原因之一：它是目前 OpenAI 中档主力的默认选择，6.3 系列未推出 Sol。

## 规格与价格

| 项目 | 数值 |
|---|---|
| 模型 ID | `gpt-6.2-sol` |
| 输入 / 缓存输入 / 输出（每百万 token） | $2 / $0.10 / $10 |
| 开放范围 | ChatGPT Work、Codex、API |

## 能力要点（OpenAI 公布口径）

- FrontierCode 2.0：43.8%，与 Astra 的 44.2% 差 0.4 个百分点，单任务成本约为 Astra 的五分之一。
- LifeVal：83.8%，高于 GPT-6 Astra 的 79.8%，成本约为后者的七分之一。

## 典型用途

| 场景 | 说明 |
|---|---|
| 日常编码 | 函数级修改、单测、代码解释 |
| 客服 / 工单 | 多步业务流、结构化输出 |
| 常规文案 | 改写、摘要、批量生成 |
| Agent 中档 | 后台请求、工具调用链 |

需要跨文件重构、深度调试或长文推理时，再切到 `gpt-6.3-astra`。

## 接入示例

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["RELAY_API_KEY"], base_url="https://token173.net/v1")

r = client.chat.completions.create(
    model="gpt-6.2-sol",
    messages=[{"role": "user", "content": "给这个函数补三个边界用例的单测。"}],
)
print(r.choices[0].message.content)
```

## 注意事项

- ID 用点号连接：`gpt-6.2-sol`。
- 价格与 6.1 Sol 一致，从 6.1 Sol 迁移主要验证质量差异。
- 以控制台当前模型列表为准。

## 相关

- 平台官网：https://token173.net
- GPT 专题：https://github.com/Token173/gpt-api
- 三档绑法：https://token173.github.io/articles/gpt-6-3-astra/
