# GPT-6.3 Astra（`gpt-6.3-astra`）

OpenAI 2027-12-11 发布的旗舰模型，是 `gpt-6.2-astra` 的同价替换：价格没变、上下文没变，新增原生音频输入、视频理解工具 `video_read` 和最长 24 小时的持续推理（persistent reasoning）。截至发布，6.3 只有 Astra 一款，没有 6.3 Sol / Terra。

## 规格与价格

| 项目 | 数值 |
|---|---|
| 模型 ID | `gpt-6.3-astra` |
| 标准价（每百万 token） | 输入 $8 / 缓存输入 $0.40 / 输出 $40 |
| 长上下文（输入超过 272K） | $16 / $0.80 / $60（整条请求按此计） |
| Batch 批处理 | $4 / $20（标准档半价） |
| Fast 快速档 | $16 / $80（标准档两倍，不支持 Ultrafast） |
| 上下文 | 1.05M token |
| 接口 | OpenAI 兼容 `/v1/chat/completions`；音频输入与持续推理走 Responses API |

## 相对 6.2 Astra 的变化

- **原生音频输入**：声音直接按 token 计费（每秒约 20 个输入 token，一分钟约 1,200 个，按 $8 约 1 美分/分钟），不需要先转写。
- **`video_read` 工具**：模型自行挑选要看的视频片段，必要时回看高帧率或听声音，只输出文本，不是视频生成。
- **持续推理**：在 Responses API 里给定目标，每轮最长跑 24 小时，期间自调用工具、检查结果并重试。**开启时不要填 reasoning effort**，先设预算上限。
- API 标准档 / 快速档响应速度官方称约快 25%。

## 官方评测口径（与同批公布模型对比）

| 评测项 | GPT-6.3 Astra | Claude Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|
| Vals Index v2.3 | 71.7% | 70.4% | 69.8% |
| AA Intelligence Index v5.0.2 | 64.0 | 64.8 | 61.5 |
| Terminal-Bench 4.1 | 67.3% | 65.8% | 61.2% |
| FrontierCode-AA 2.0 | 48.4% | 48.8% | 44.4% |
| Vals Code Migration v1.1 | 89.6% | 85.8% | 75.8% |
| Terminal-Bench-Science 0.1 | 78.9% | 74.6% | 70.5% |

九项中 Astra 拿到七个最高分；厂商自测，不代表你的业务能省同样比例。

## 接入示例

```bash
curl https://token173.net/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.3-astra",
    "messages": [{"role": "user", "content": "把这个模块的架构决策整理成一份评审纪要。"}]
  }'
```

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["RELAY_API_KEY"], base_url="https://token173.net/v1")

r = client.chat.completions.create(
    model="gpt-6.3-astra",
    messages=[{"role": "user", "content": "这个模块的架构决策整理成评审纪要。"}],
)
print(r.choices[0].message.content)
```

## 从 6.2 Astra 迁移要改什么

1. 只改模型名：`gpt-6.2-astra` → `gpt-6.3-astra`，其余参数、工具、推理档位可保留。
2. **删掉 `pro` 推理模式**：6.3 Astra 不支持。
3. **删掉 `ultrafast` 服务档位**：不支持，改成 `fast` 或留空。
4. 长上下文超过 272K 会整条按 $16 / $60 计费，跑之前先估长度。
5. 持续推理不要把 reasoning effort 一起传，并设置预算上限。
6. 以 Token173 控制台当前模型列表为准；未上架前保留降级到 `gpt-6.2-astra` / `gpt-6.2-sol` 的路径。

## 安全口径

Preparedness Framework 评级与 6.2 系列同档：网络安全 Critical，生物化学与 AI 自我改进 High。长程 Agent 场景请自行设置工具权限、人工确认节点和预算上限。

## 相关

- 平台官网：https://token173.net
- GPT 专题：https://github.com/Token173/gpt-api
- GPT 6.1–6.2 型号对照：https://token173.github.io/articles/gpt-6-1-6-2-astra-sol-terra/
- GPT-6.3 Astra 发布解读：https://token173.github.io/articles/gpt-6-3-astra/

型号、价格与计费档位会调整，接入前以平台控制台与 OpenAI 官方模型页当前公示为准。
