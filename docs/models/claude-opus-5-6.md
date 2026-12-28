# Claude Opus 5.6（`claude-opus-5-6`）

Anthropic 2027-12-21 发布的旗舰模型，与 5.5 同价换代。官方定位为长程 Agent 编码、专业知识工作、视觉与空间理解；发布会曾因生物安全考虑推迟。

## 规格与价格

| 项目 | 数值 |
|---|---|
| 模型 ID | `claude-opus-5-6` |
| 标准价（每百万 token） | 输入 $4 / 输出 $20 |
| 缓存读 | $0.20 |
| Batch 批处理 | $2 / $10 |
| Fast 快速档 | $8 / $40，最高约 2.5 倍速（发布时仅 Google Cloud） |
| 上下文 / 最大输出 | 1M / 128K |
| 知识截止 | 2027-10 |
| 退役时间 | 2027-12-21 前不退役 |
| 思考模式 | adaptive thinking 常开，关闭会报错；默认 effort 为 Medium |

## 能力与评测（Anthropic 公布口径，最高 effort）

| 评测项 | Opus 5.6 | Opus 5.5 | Sonnet 5.6 |
|---|---|---|---|
| FrontierCode 2.0 Main | 57.6% | 47.3% | 52.1% |
| Terminal-Bench 4.1 | 73.0% | 69.2% | 67.9% |
| Terminal-Bench-Science 0.1 | 79.3% | 58.7% | 74.9% |
| Harvey LAB 2.0（Elo） | 2219 | 2031 | 2109 |
| AA Intelligence Index v5.1 | 65 | 55 | 59 |
| AutomationBench 1.5 | 63.0% | 27.0% | 50.0% |
| HealthBench Professional | 76.7% | 71.4% | 76.1% |
| BenchCAD 2.1 | 91.4% | 65.3% | 82.0% |
| RoboDojo Sim | 82.2% | 39.4% | 59.6% |

默认 Medium 档 FrontierCode 2.0 得 56%（Opus 5.5 为 31%）。纯业务流程自动化可对照 Gemini 4 Neon（AutomationBench 1.5 为 71.0%）。

## 接入示例（Anthropic 原生协议）

```bash
curl https://token173.net/v1/messages \
  -H "x-api-key: sk-你的令牌" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 2048,
    "messages": [{"role": "user", "content": "这个函数有什么性能问题？"}]
  }'
```

Base URL 用 `https://token173.net`，**不要带 `/v1`**（Claude Code 里设 `ANTHROPIC_BASE_URL` 同理）。

## 从 5.5 迁移注意事项

1. **思考不能关**：adaptive thinking 常开，关闭 thinking 会报错；原来不带 thinking 的用法改成 effort=Low 并调大 `max_tokens`。
2. **默认 effort 为 Medium**：需要与 5.5 公平对比时显式指定 effort。
3. **30 天数据保留要求**：除非符合零数据保留（ZDR）条件，否则 API 返回 400。
4. **对话中途编辑会 400**：修改历史轮次、系统提示词或工具列表可能返回 `bound to a different conversation`。
5. **结构化输出**：可能以 `schema_enforcement_failed` 作为 stop_reason，解析 JSON 前先检查；非标准 JSON Schema 关键字会 400。
6. **MCP 服务器名**：像 `localhost:8080` 这样的名字会 400。
7. **computer use 工具版本**：`computer_20251124` 在 Bedrock 返回 400，改用 `computer_toolset_20260801`。
8. **Batch 输出**：`output-300k` beta 头失效，批处理输出上限 128K。
9. 好消息：单次请求 strict tools 上限从 20 提到 256。

## 安全护栏

对生物、网络安全、少量 AI 预训练研究与密码学有更严分类器；App 命中后自动转旧模型，API 侧需开发者自行开启。涉及相关领域建议先留在 5.5 或申请官方验证计划。

## 相关

- 平台官网：https://token173.net
- Claude 全系接入：https://github.com/Token173/claude-api
- Claude 5.6 专题：https://github.com/Token173/claude-opus-5-6
- 发布解读：https://token173.github.io/articles/claude-opus-5-6-sonnet-5-6/
