> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# Claude Opus 5.6 与 Sonnet 5.6 发布：同价升级，怎么选、怎么迁

12 月 21 日 Anthropic 同时发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，API 里的模型 ID 分别是 `claude-opus-5-6` 和 `claude-sonnet-5-6`。两款都是同价换代：Opus 5.6 输入 $4 / 输出 $20，Sonnet 5.6 输入 $2 / 输出 $10，和前代 5.5 一模一样。

变化有两个关键词：Opus 5.6 把视觉、空间理解和长程编码拉高了一大截；Sonnet 5.6 直接成了 claude.ai 免费版的默认模型。另外还有一堆 API 行为变化，从 5.5 直接改个模型名迁过去，很可能会踩坑。

## 两款型号的定位和价格

| 型号 | API ID | 定位 | 输入 / 输出（每百万 token） | 上下文 / 最大输出 |
|---|---|---|---|---|
| Claude Opus 5.6 | `claude-opus-5-6` | 长程 Agent 编码、专业知识工作、视觉与设计 | $4 / $20，缓存读 $0.20 | 1M / 128K |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | 速度与智能的平衡，高频日常与规模化任务 | $2 / $10，缓存读 $0.10 | 1M / 128K |
| Claude Fable 5.2 | `claude-fable-5-2` | 前沿任务线，单价最高 | $8 / $40 | 1M / 128K |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 分类、抽取、路由等超高频小任务 | $0.10 / $0.50 起 | — |

几个计费细节：

- **Batch 批处理半价**：Opus 5.6 为 $2 / $10，Sonnet 5.6 为 $1 / $5。
- **Opus 5.6 有 Fast 快速档**：$8 / $40，最高约 2.5 倍速度。发布时该档只在 Google Cloud 上提供，Claude 平台标的是「即将支持」。
- **Sonnet 5.6 在 Claude Code 里默认档位成本高约 10%**：官方说它为了把编码做扎实，会把更多工具拉进上下文。想省成本，把 effort 调到 Low，结果仍强于 Sonnet 5.5，单次成本也更低。
- 两款的知识截止都到 2027 年 10 月，官方承诺 2027 年 12 月 21 日前不会退役。

## 和上一代比，强在哪

**Opus 5.6**：官方说它比 Opus 5.5 更「较真」，会更深地读原始资料、更多次地检查自己的结果。最明显的提升在视觉和空间感知——搭仿真、做可视化、前端开发、读密集图表和文档、生成 3D 模型，以及靠写代码产出图像和视频（它本身不是图像/视频模型，是写代码渲染出来的）。官方演示里，让它用十分钟在浏览器标签页里搭一台能跑 Linux 桌面的虚拟电脑，Opus 5.5 说时间不够没做完，Opus 5.6 五次里成功三次。

**Sonnet 5.6**：官方定位是「速度与智能的最佳组合」，任务做得更稳。有一个外部测试者的例子：让它审计 540 页公司文档，Sonnet 5.6 找出了 94% 的人为埋错，Sonnet 5.5 只有 65%。在修设计稿与代码不一致的 bug 上，Sonnet 5.6 比 5.5 多修了 34%。

## 官方评测口径对比

下表来自 Anthropic 发布公告，除特别说明外取各模型最高 effort 档，属于厂商自测，不等于你的业务能拿到同样提升。

| 评测项 | Opus 5.6 | Opus 5.5 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon |
|---|---|---|---|---|---|
| FrontierCode 2.0 Main（编程） | 57.6% | 47.3% | 52.1% | 44.1% | 46.2% |
| Terminal-Bench 4.1（终端编程） | 73.0% | 69.2% | 67.9% | 67.3% | 65.2% |
| Terminal-Bench-Science 0.1（科研） | 79.3% | 58.7% | 74.9% | 78.9% | 70.5% |
| Harvey LAB 2.0（法律，Elo） | 2219 | 2031 | 2109 | 1996 | 1719 |
| AA Intelligence Index v5.1 | 65 | 55 | 59 | 61 | 59 |
| AutomationBench 1.5（业务流程） | 63.0% | 27.0% | 50.0% | 45.0% | 71.0% |
| HealthBench Professional | 76.7% | 71.4% | 76.1% | 72.0% | 75.1% |
| BenchCAD 2.1（带工具） | 91.4% | 65.3% | 82.0% | — | — |
| RoboDojo Sim（机器人仿真） | 82.2% | 39.4% | 59.6% | 75.5% | 44.2% |

怎么看这张表：

- Opus 5.6 在十项官方披露里都赢过 Opus 5.5 和 Fable 5.2，而且单价只有 Fable 的一半。
- 和 GPT-6.3 Astra 比，Opus 5.6 在共同项目上领先，科研项 79.3% 对 78.9% 只差 0.4 个百分点，基本算打平。Anthropic 还说 Opus 5.6 在 High 档就能对上 GPT-6.3 Astra 的最高分，而成本约为三分之一，但这个成本是它自己按 token 数估算的。
- Gemini 4 Neon 在 AutomationBench 1.5 上以 71.0% 领先，Opus 5.6 只有 63.0%，纯业务流程自动化这类任务别急着全切。
- Sonnet 5.6 在 Terminal-Bench 4.1 上 67.9%，略低于 Sonnet 5.5 的 68.8%；其余项目基本都高过前代，多数还高过 Opus 5.5。

**默认档位的差距比峰值更大。** 两款新模型默认都是 Medium effort。官方给的 FrontierCode 2.0 数据：Medium 档 Opus 5.6 得 56%，Opus 5.5 只有 31%；Sonnet 5.6 得 47%，Sonnet 5.5 只有 15%，但 Sonnet 5.6 单次成本 $0.59，比 5.5 的 $0.37 贵；把它调到 Low 级仍有 42%，成本 $0.48。也就是说，Sonnet 5.6 真的想省，先试 Low，别直接按默认档跑量。

## 安全与迁移：改模型名之前先看这几条

这次两款的防护措施明显更严。Anthropic 称 Opus 5.6 的发布被推迟过，因为要先把生物安全护栏补强——官方表示在没有护栏的情况下 Opus 5.6 达到了其 RSP 的 CB-2 阈值。现在覆盖生物、网络安全、一小块 AI 研究（只针对 LLM 预训练，不是日常写代码或普通机器学习）、密码学；命中分类器的请求在 App 里会自动转给更早的模型，在 API 侧需要开发者自己开启。

迁移时常见的坑：

1. **思考不能关。** 两款都是 adaptive thinking 常开，请求里如果设置关闭 thinking 会直接报错。原来用 Sonnet 5.5 不带 thinking 的用法，迁移时改成 effort 设 Low，并调大 `max_tokens`。
2. **Sonnet 5.6 默认 effort 从 High 降到 Medium。** 想和 5.5 做公平对比，要显式指定 effort。
3. **Opus 5.6 要求 30 天数据保留。** 除非组织符合零数据保留（ZDR）条件，否则 API 会返回 400，迁移前先和合规确认。
4. **对话中途编辑会报错。** 修改历史轮次、系统提示词或工具列表，可能返回 "bound to a different conversation" 的 400，会裁剪历史的 Agent 要检查。
5. **结构化输出。** 响应可能以 `schema_enforcement_failed` 这个 stop_reason 结尾，解析 JSON 前先检查；多数非标准 JSON Schema 关键字现在会直接 400。
6. **MCP 服务器名**：像 `localhost:8080` 这样的名字会返回 400。
7. **computer use 工具版本**：`computer_20251124` 在 Bedrock 上返回 400，改到 `computer_toolset_20260801`。
8. **Batch 输出**：`output-300k` beta 头不再生效，批处理输出上限停在 128K。

一个好变化：单次请求可携带的 strict tools 上限从 5.5 的 20 个提升到 256 个。

## 怎么选

| 你的情况 | 建议 |
|---|---|
| 现在用 Opus 5.5 | 同价、各项评测更高，过一遍迁移清单就切；受限于 30 天数据保留或依赖超长 batch 输出的先别急 |
| 现在用 Sonnet 5.5 | 先在 Low / Medium 档实测，编程提升大，但默认档成本会涨一点 |
| 现在用 Fable 5.2 | 拿 Opus 5.6 做一次对照，多数项目上 5.6 更便宜也更强 |
| 现在用 GPT-6.3 Astra | 编码和法律类任务可以拿 Opus 5.6 对比；科研类基本打平 |
| 做纯业务流程自动化 | Gemini 4 Neon 在 AutomationBench 上仍领先，先保留 |
| 涉及生物、密码学或 LLM 预训练研究 | 暂时留在 5.5，等分类器误伤率降下来再说 |

日常分工上，可以这样绑：高频、边界清楚的活交给 `claude-sonnet-5-6`；长程编码、跨文件重构、要读图读表、跑十几小时没人盯的大任务交给 `claude-opus-5-6`；最前沿、单次难度极高的任务再考虑 `claude-fable-5-2`。

## 接入示例

走 Anthropic 原生协议：

```bash
curl https://token173.net/v1/messages \
  -H "x-api-key: sk-你的令牌" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 2048,
    "messages": [{"role": "user", "content": "这段代码有什么并发问题？"}]
  }'
```

Claude Code 只需要换两个变量（Base URL 末尾不要带 `/v1`）：

```bash
export ANTHROPIC_BASE_URL="https://token173.net"
export ANTHROPIC_API_KEY="sk-你的令牌"
```

## 接入时核对这几项

1. **ID 从 `/v1/models` 复制。** 是 `claude-opus-5-6`、`claude-sonnet-5-6`，带点号写法（如 `claude-opus-5.6`）在部分客户端里会被当成不同名字。
2. **确认平台是否已上架。** 新品从官方发布到中转平台上架有时间差，以 Token173 控制台当前模型列表为准，没上架前保留降级到 `claude-opus-5-5` / `claude-sonnet-5-5` 的路径。
3. **检查 thinking 相关参数。** 关闭思考的请求会被拒绝，老代码里如果显式传了禁用思考的参数要先删掉。
4. **Effort 档位要显式写。** 尤其 Sonnet 5.6 默认档位变了，做对比时别拿不同档位比。
5. **数据保留要求。** 涉及 Opus 5.6 的项目先确认合规口径。

型号、价格和计费档位都会调整，接入前以平台控制台与 Anthropic 官方模型页当前公示为准；中转平台的倍率口径另算，别把官方单价直接当账单单价。