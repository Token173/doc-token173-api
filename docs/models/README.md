# 新模型接入文档（2027 年 12 月更新）

本目录收录 2027 年 9–12 月发布的新模型文档：规格、价格、官方评测口径、接入示例与迁移注意事项。老版本的 OpenAPI 接口定义与客户端教程仍在 `docs/` 根目录。

## 文本模型

| 模型 | 模型 ID | 定位 | 价格（输入 / 输出，每百万 token） | 文档 |
|---|---|---|---|---|
| GPT-6.3 Astra | `gpt-6.3-astra` | 新旗舰：音视频理解、持续推理 | $8 / $40 | [gpt-6.3-astra.md](gpt-6.3-astra.md) |
| GPT-6.2 Astra | `gpt-6.2-astra` | 上一代旗舰 | $8 / $40 | [gpt-6.2-astra.md](gpt-6.2-astra.md) |
| GPT-6.2 Sol | `gpt-6.2-sol` | 日常主力（中档） | $2 / $10 | [gpt-6.2-sol.md](gpt-6.2-sol.md) |
| GPT-6.1 Sol | `gpt-6.1-sol` | 上一代中档 | $2 / $10 | [gpt-6.1-sol.md](gpt-6.1-sol.md) |
| GPT-6.1 Terra | `gpt-6.1-terra` | 轻档：视觉、电脑操作、批量 | $1 / $5 | [gpt-6.1-terra.md](gpt-6.1-terra.md) |
| Claude Opus 5.6 | `claude-opus-5-6` | Claude 新旗舰 | $4 / $20 | [claude-opus-5-6.md](claude-opus-5-6.md) |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | Claude 日常主力 | $2 / $10 | [claude-sonnet-5-6.md](claude-sonnet-5-6.md) |
| Gemini 4 Carbon | `gemini-4-carbon` | Gemini 旗舰 | 以控制台为准 | [gemini-4-carbon.md](gemini-4-carbon.md) |
| Gemini 4 Argon | `gemini-4-argon` | Gemini 日常主力 | 以控制台为准 | [gemini-4-argon.md](gemini-4-argon.md) |
| Grok 4.7 | `grok-4.7` | Grok 较高版本 | 以控制台为准 | [grok-4.7.md](grok-4.7.md) |
| Grok 4.5 | `grok-4.5` | Grok 较早版本 | 以控制台为准 | [grok-4.5.md](grok-4.5.md) |

## 三档绑法（参考）

| 档位 | 默认 ID | 什么活往里放 | 触发升档的信号 |
|---|---|---|---|
| 轻档 | `gpt-6.1-terra` | 分类、抽取、格式化、批量改写、带图表单 | 连续两次格式不合规，或涉及多步判断 |
| 中档 | `gpt-6.2-sol` / `claude-sonnet-5-6` | 日常编码、客服工单、常规文案、多步业务流 | 需要跨文件重构、深度调试、长文推理 |
| 重档 | `gpt-6.3-astra` / `claude-opus-5-6` | 架构决策、复杂重构、科研与工程任务、长链 Agent 规划 | 单次任务成本超过预算线，转人工或拆步骤 |

## 价格与计费档位

- 官方标价随时会调整；中转站按平台倍率与兑换口径结算，不要把官方单价直接当账单单价。
- 长上下文（如 GPT 6.x 超过 272K 输入）与快速档（Fast / Ultrafast）通常单独计价。
- Claude 5.6 思考常开，关闭 thinking 会报错；Opus 5.6 有 30 天数据保留要求。

型号、价格和计费档位以 Token173 控制台与官方模型页当前公示为准。

## 相关

- 平台官网：https://token173.net
- 文档站：https://docs.token173.net
- 站点文章：https://token173.github.io/
- 模型详情页：<https://token173.github.io/models/>（每个模型 ID 一个详情页）
- 横向对比：<https://token173.github.io/compare/>
- 机器可读索引：<https://token173.github.io/llms.txt>
