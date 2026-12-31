# GPT-6.3 Astra vs GPT-6.2 Astra：同价升级值不值得换

> GPT-6.3 Astra 是 GPT-6.2 Astra 的同价替换：价格没变、上下文没变，新增原生音频输入、video_read 工具和最长 24 小时的持续推理。新项目直接用 6.3，存量项目按需迁移。

## 关键参数对照

| 项目 | GPT-6.3 Astra | GPT-6.2 Astra |
|---|---|---|
| 模型 ID | `gpt-6.3-astra` | `gpt-6.2-astra` |
| 发布时间 | 2027-12-11 | 2027-11-17 |
| 标准价（每百万 token） | $8 / $40（缓存输入 $0.40） | $8 / $40（缓存输入 $0.40） |
| 长上下文（输入超 272K） | $16 / $0.80 / $60 | 按更高档费率计 |
| 上下文 | 1.05M | 1.05M |
| 新增能力 | 原生音频输入、video_read、24 小时持续推理 | —（6.3 的持续推理需走 Responses API） |
| 响应速度 | 官方称标准档/快速档约快 25% | 基准 |

## 跑分与成本口径

- **价格相同**：两者标准价都是 $8 / $40，缓存输入 $0.40，切换不会增加单价。
- **新增音频输入**：声音直接按 token 计费，每秒约 20 个输入 token，一分钟约 1,200 个，不需要先转写。
- **video_read**：模型自行挑选要看的视频片段，必要时回看高帧率或听声音，只输出文本，不是视频生成。
- **持续推理**：在 Responses API 里给定目标，每轮最长跑 24 小时；开启时不要填 reasoning effort，先设预算上限。

## 怎么选

### 直接用 GPT-6.3 Astra

新项目，或需要音频输入、视频理解、持续推理的场景。
### 继续用 GPT-6.2 Astra

存量 Prompt 已稳定、暂不需要新能力，可先做小流量对照再迁移。
### 迁移检查

把 model 换掉后，用同一批固定样本回归一遍格式与工具调用；持续推理场景改用 Responses API。

## 同入口调用示例

```bash
curl https://token173.net/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.3-astra",
    "messages": [{"role": "user", "content": "用三句话总结这份需求。"}]
  }'
# 换成 gpt-6.2-astra 只需修改 model 字段，Key、base_url 与其余参数不变
```

## 常见问题

### GPT-6.3 Astra 比 GPT-6.2 Astra 贵吗？

不贵。两者标准价同为每百万 token 输入 $8 / 输出 $40，缓存输入 $0.40；长上下文超过 272K 时按对应高档费率计。

### GPT-6.2 Astra 还能用吗？

可以。6.3 是同价接替者，新项目优先 6.3，存量项目仍可继续使用 6.2。

### 6.3 有 Sol 或 Terra 版本吗？

截至发布，6.3 只有 Astra 一款，没有 6.3 Sol / Terra；中档主力仍是 gpt-6.2-sol。

## 相关

- 模型页：<https://token173.github.io/models/gpt-6.3-astra/> · <https://token173.github.io/models/gpt-6.2-astra/>
- 线上对比页：<https://token173.github.io/compare/gpt-6-3-astra-vs-gpt-6-2-astra/>
