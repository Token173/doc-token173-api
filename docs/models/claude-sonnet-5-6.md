# Claude Sonnet 5.6（`claude-sonnet-5-6`）

Anthropic 2027-12-21 发布的日常主力模型，定位「速度与智能的最佳组合」，是 claude.ai 免费版的默认模型。与 5.5 同价。

## 规格与价格

| 项目 | 数值 |
|---|---|
| 模型 ID | `claude-sonnet-5-6` |
| 标准价（每百万 token） | 输入 $2 / 输出 $10 |
| 缓存读 | $0.10 |
| Batch 批处理 | $1 / $5 |
| 上下文 / 最大输出 | 1M / 128K |
| 知识截止 | 2027-10 |
| 退役时间 | 2027-12-21 前不退役 |
| 思考模式 | adaptive thinking 常开；**默认 effort 由 5.5 的 High 降为 Medium** |

## 能力与评测（Anthropic 公布口径，最高 effort）

| 评测项 | Sonnet 5.6 | Opus 5.6 | Sonnet 5.5 |
|---|---|---|---|
| FrontierCode 2.0 Main | 52.1% | 57.6% | — |
| Terminal-Bench 4.1 | 67.9% | 73.0% | 68.8% |
| Terminal-Bench-Science 0.1 | 74.9% | 79.3% | — |
| Harvey LAB 2.0（Elo） | 2109 | 2219 | — |
| AA Intelligence Index v5.1 | 59 | 65 | — |
| AutomationBench 1.5 | 50.0% | 63.0% | — |
| HealthBench Professional | 76.1% | 76.7% | — |
| BenchCAD 2.1 | 82.0% | 91.4% | — |
| RoboDojo Sim | 59.6% | 82.2% | — |

- Medium 档 FrontierCode 2.0 得 47%（Sonnet 5.5 为 15%，但单次成本 $0.59 高于 5.5 的 $0.37）；Low 档仍有 42%，成本 $0.48。
- Terminal-Bench 4.1 是披露项里少数略低于 5.5 的一项，其余基本高过前代。

## 接入示例

```python
import anthropic

client = anthropic.Anthropic(api_key="sk-你的令牌", base_url="https://token173.net")

msg = client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "把这段代码改成异步。"}],
)
print(msg.content[0].text)
```

Claude Code：

```bash
export ANTHROPIC_BASE_URL="https://token173.net"
export ANTHROPIC_API_KEY="sk-你的令牌"
```

Base URL 末尾不要加 `/v1`；进 Claude Code 后用 `/model claude-sonnet-5-6` 切换。

## 注意事项

1. 默认 effort 从 High 变为 Medium，做 5.5 对比实验时要显式指定 effort。
2. 思考不能关，关闭会直接报错。
3. 同样适用 5.6 系列的 API 变化：结构化输出 stop_reason、MCP 命名、Batch 输出上限 128K 等（见 Opus 5.6 文档）。
4. 以控制台当前模型列表为准，未上架前保留降级到 `claude-sonnet-5-5` 的路径。

## 相关

- 平台官网：https://token173.net
- Claude 全系接入：https://github.com/Token173/claude-api
- Claude 5.6 专题：https://github.com/Token173/claude-opus-5-6
- Claude Opus 5.6：https://github.com/Token173/doc-token173-api/blob/main/docs/models/claude-opus-5-6.md
