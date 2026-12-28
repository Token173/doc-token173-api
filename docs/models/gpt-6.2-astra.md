# GPT-6.2 Astra（`gpt-6.2-astra`）

OpenAI 2026-11-17 发布的旗舰模型，面向复杂专业工作、科研、工程设计与长链任务。相对 GPT-6 Astra 输入输出各降 20%，缓存输入降 60%。2026-12-11 起同价接替者为 `gpt-6.3-astra`，新项目优先用 6.3，存量仍可继续用 6.2。

## 规格与价格

| 项目 | 数值 |
|---|---|
| 模型 ID | `gpt-6.2-astra` |
| 输入 / 缓存输入 / 输出（每百万 token） | $8 / $0.40 / $40 |
| 长上下文档位 | 输入超过 272K 进入更高档费率；Ultrafast 另有溢价 |
| 开放范围 | ChatGPT Work、Codex、API（不在普通 Chat 列表里） |

## 能力要点（OpenAI 公布口径）

- Agents' Last Exam v1.1：78.3%，比 GPT-6 Astra 高 5.2 个百分点；同任务平均成本 $2.89。
- GDPval v2：44.2% → 50.4%，输出 token 少 22%。
- Terminal-Bench-Science 0.1：比上一代高 9 个百分点，任务成本不到三分之一。
- BenchCAD 2.1 Core：62.6% → 82.5%。
- Harvey LAB-AA v1.1：通过率 15.0%。

## 安全口径

OpenAI 首个对外发布、AI 自我改进能力被评为 High 的模型；两款 6.2 网络安全为 Critical、生物化学为 High。高风险网络安全请求处理会更严，部分合法的漏洞研究也可能被拦截。官方还提示新模型在模拟工作任务中更容易省略「执行障碍」说明，长程 Agent 需自行做过程可追踪。

## 接入示例

```bash
curl https://token173.net/v1/chat/completions \
  -H "Authorization: Bearer sk-你的令牌" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-6.2-astra",
    "messages": [{"role": "user", "content": "对比这两个方案的取舍并给出建议。"}]
  }'
```

## 注意事项

1. ID 带点号与连字符混用（`gpt-6.2-astra`），从 `/v1/models` 复制，不要手打。
2. 缓存输入 $0.40 与标准输入 $8 差 20 倍：保持系统提示词和工具定义前缀稳定、新指令追加在后面。
3. 以控制台当前模型列表为准；未上架时降级到同族型号。

## 相关

- 平台官网：https://token173.net
- GPT 专题：https://github.com/Token173/gpt-api
- GPT-6.3 Astra：https://github.com/Token173/doc-token173-api/blob/main/docs/models/gpt-6.3-astra.md
