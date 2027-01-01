> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Claude选型：Fable/Opus/Sonnet/Haiku

> **摘要**：给 Claude 做生产选型，可先用 Sonnet 建立基线，再按任务难度、首字延迟和账单决定何时升级或降档。本文并排比较四款模型的规格、价格与配额，梳理旧请求迁移时容易遇到的接口错误，并给出 Anthropic 直连及第三方网关的 Python 接入示例。

> **标签**：人工智能 / 数据库 / Claude / API接入 / 模型选型

---

如果团队还没有一套可复现的模型评测，先用 **Claude Sonnet 5.5** 跑一遍真实业务，建立质量、时延和费用基线。然后只改模型，比较三类结果：难题交给 **Opus 5.5** 后，返工是否减少；简单请求切到 **Haiku 5.5** 后，尾延迟和账单是否下降；特别长的任务迁到 **Fable 5.5** 后，既有结果和运行状态能否在中断后恢复。这样比一开始就按模型档位分流更容易定位收益。

下列型号、价格和额度用作选型测算口径，未独立核验。正式接入前，先对照 Anthropic 文档和账号可用模型清单，再确认所用入口支持的协议与参数；官方报价也不能直接套到第三方账单上。

## 先分流量，再定模型

| 要解决的问题 | 建议先测 | 验收时看什么 |
|---|---|---|
| IDE 辅助、单元测试、SQL 分析、客服问答或日常工具调用 | Claude Sonnet 5.5 | 首字时间、输出可用率，以及达到同一验收标准所需的修改次数 |
| 日志抽取、数据清洗、内容初审、意图识别和子智能体分流 | Claude Haiku 5.5 | 误分率、字段校验通过率和高峰期尾延迟；离线作业可另测 Batch API |
| 遗留系统改造、跨文件依赖梳理、复杂科研推理或视觉界面操作（Computer Use） | Claude Opus 5.5 | 跨文件修改是否一致、测试能否通过、工具调用失败后是否继续沿用正确状态 |
| 持续数小时的智能体作业、跨学科研究、大型资料分析 | Claude Fable 5.5 | 阶段成果是否可核查，任务能否续跑，长文档结论能否追溯到证据 |
| 共享池饱和时仍须交付的关键请求 | 验证 Fable 5.5 备路 | 配额是否独立，切换后的时延、质量与成本是否可接受 |

模型升级不能替代工作流验收。以跨模块重构为例，可以先让 Sonnet 产出依赖清单，再用同一仓库快照和测试命令比较 Opus 的改动质量。评测应计入失败重试、工具等待和人工复核；只看最终回答，很容易漏算一次看似便宜、实际反复返工的请求。

Fable 5.5 的定位是向开发者普遍开放的旗舰推理档，相关的 **Claude Mythos 5.5** 则只面向通过特定验证计划的组织。对编辑器内联补全或高频交易查询这类严格要求毫秒级响应的场景，Fable 与 Opus 的常开思考会增加首字时间风险，即使流式输出也无法消除模型在首段返回前的等待。

## 规格相近，运行方式有别

四款模型的上下文规格均为 **100 万 Token（1M）**，常规最大输出为 **12.8 万 Token（128K）**，知识截止时间均为 **2027 年 1 月**。Sonnet 5.5 另有 Batch 测试版，最大输出可到 **30 万 Token**；这项额度要与常规在线请求区分。

| 型号 | API 模型 ID | 相对响应速度 | 思考设置 | 默认 `effort` |
|---|---|---|---|---|
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 快 | 自适应，缺省开启 | `high` |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 四款中最快 | 自适应 | `medium` |
| Claude Opus 5.5 | `claude-opus-5-5` | 中等 | 自适应，持续启用 | `medium` |
| Claude Fable 5.5 | `claude-fable-5-5` | 中等 | 自适应，持续启用 | `high` |

`effort` 是控制模型推理投入的设置，表中的默认值不能直接用来给模型质量排序。评测时宜记录相同应用负载下的首字时间（TTFT）、输出耗时和最终完成时间。还要把请求的输入和预留生成空间一起纳入上下文预算：生成触到 1M 边界时可能收到 `model_context_window_exceeded`。对超长文档任务，最好在提交前按章节筛选内容，或为工具结果和最终回答留出空间。

## 费用和限流要一起算

下表以美元计，单位均为每百万 Token（MTok）。缓存读取占比是读取单价相对常规输入单价的比例。Haiku 的阶梯看**单次请求**的输入长度，同一业务的短指令与长文档应分开估算。

| 模型与输入区间 | 常规输入 | 输出 | 缓存读取 | 读取价占常规输入价 |
|---|---:|---:|---:|---:|
| Claude Sonnet 5.5 | US$2.00 | US$10.00 | US$0.10 | 5.0% |
| Claude Haiku 5.5（≤100,000 Token） | US$0.10 | US$0.50 | US$0.01 | 10% |
| Claude Haiku 5.5（>100,000 Token） | US$0.50 | US$2.50 | US$0.05 | 10% |
| Claude Opus 5.5 | US$4.00 | US$20.00 | US$0.20 | 5.0% |
| Claude Fable 5.5 | US$8.00 | US$40.00 | US$0.20 | 2.5% |

- **输出费用要看用量字段。** 内部 Thinking Tokens 按输出费率计入账单，即使界面上只展示简短结论，也不能按可见文本长度推算总费用。
- **离线作业单独评估。** 异步 Batch API 的输入和输出均按常规费率的 50% 计。报表整理、批量标签生成等可以等待的任务，适合和在线请求分开测算。
- **缓存同时涉及写和读。** 提示缓存缺省保留 5 分钟，订阅模式下约 1 小时。Haiku 5.5 的 5 分钟写入价分别为 US$0.125/MTok（≤100K）和 US$0.625/MTok（>100K）。先看公共前缀能否在有效期内反复使用，再决定是否启用缓存。
- **短前缀也可能有复用价值。** Opus 5.5 的可缓存前缀最短为 512 Token；Sonnet 5.5 对应为 1,024 Token。固定工具定义、业务规则与每轮变化的内容可以分开组织，便于控制前缀变化。

Anthropic 的使用层级为 **Start、Build、Scale**。在 Start 档，Opus 5.5、Sonnet 5.5 和 Haiku 5.5 共用 **4,000 RPM、2,000,000 ITPM、400,000 OTPM**，分别对应每分钟请求、输入 Token 和输出 Token 的上限。换到同池内的另一款模型，不会让已用完的配额恢复。Fable 5.5 使用独立池，且不与 Fable 5.5 或 Fable 5.5 共用限额；独立池的具体可用额度仍要看自己的账号。

容量规划时把互动请求和重型任务分开排队，分别限制并发，再按业务优先级安排退避、延后或切换备路。多建几个密钥可以方便管理，但配额隔离必须由实际的计量边界支持。Opus 5.5 等型号支持研究预览版 **Fast Mode**，输出吞吐最高可达常规模式的 **2.5 倍**，并有额外费率。比较时分别记录首字等待和输出阶段耗时，避免将输出加速误当成整条链路等比例提速。

## 升级先改请求模板，再换模型 ID

从早期实现向 Claude 5.5、5.x 迁移，或将 API 版本切到 `2027-01-21` 及以后时，可先抓取应用实际发出的请求结构。SDK 中间件和公共配置也可能注入旧参数，只检查调用代码里的显式字段容易漏项。

| 排查项 | 迁移时的处理方式 |
|---|---|
| 手动思考预算 | 去掉 `budget_tokens`，避免触发 HTTP `400`；需要调整推理投入时使用 `effort`。 |
| 思考开关 | Fable 5.5 和 Opus 5.5 保持自适应思考。Sonnet 5.5 传 `disabled` 会返回 `400`；如果要略过前置思考，显式用 `between_tools`。 |
| 随机采样设置 | 从模板清理 `temperature`、`top_p`、`top_k`。传入非默认值会导致 `400`；输出风格、格式与发散程度改由系统提示和示例引导，仍需通过回归判断波动。 |
| 强制工具选择 | 在 Fable 5.5、Opus 5.5、Sonnet 5.5 上，`tool_choice` 设为 `any` 或指定某个 `tool` 会报 `400`。用 `auto` 并在工具定义中设 `"strict": true`；严格 Schema 约束的是参数，业务仍要处理模型未调用工具的分支。 |
| 多轮系统指令 | Opus 5.5 支持在 `user` 轮次之后加入 `role: "system"`；Sonnet 5.5 系列没有这项能力。跨模型共用消息构造器时，应避免直接复用该消息排列。 |

视觉任务也要重新跑样本。四款都可通过 Base64 或 URL 接收 JPEG、PNG、GIF、WEBP；图像长边上限由 **1,568 像素**提高至 **2,576 像素**，单张全分辨率图像的 Token 上限则从约 **1,600** 增至 **4,784**。带图片的知识库问答不能只限制文件大小，还要把图片数量、尺寸与历史消息一起纳入预算。

分词也会改变同一份资料的实际占用。Sonnet 5.5、Fable 5.5 等采用新版 Tokenizer，同等长度文本的 Token 数较旧型号约多 **30%**。建议取真实的中文、代码和日志分别测量；旧版按字符数截断的规则，迁过去后可能更早遇到上下文上限。

## 两种入口，用同一组测试验证

### Anthropic 直连：先跑通 Messages API

如果团队的部署网络和国际结算条件允许，并且需要直接使用原生特性，可以在 Anthropic Console 开通账号，按提示绑定国际双币信用卡并预充值，再从 `API Keys` 生成形如 `sk-ant-...` 的密钥。用 `pip install -U anthropic` 安装 SDK，将密钥放入环境变量 `ANTHROPIC_API_KEY`。下面的示例将 `effort` 放在请求的 `output_config` 中，并用 SDK 的 `extra_body` 传入该字段。

```python
import os

import anthropic

client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

result = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    thinking={"type": "adaptive"},
    extra_body={"output_config": {"effort": "medium"}},
    messages=[
        {
            "role": "user",
            "content": "评估订单服务与库存服务之间的一致性隐患，并提出可分阶段实施的改造方案。",
        }
    ],
)

print(result.content)
```

Messages API 默认不保存会话。客户端需要维护消息列表；工具调用续轮时，把上一轮关联的 `thinking` 块按协议原样带回，别在转存时把它当普通文本重新拼接。可用 Models API 查询账号可用型号及 `max_input_tokens` 等信息，也可在请求中设 `"stream": true` 使用 SSE。遇到要维持数小时状态、依赖沙盒环境的作业，可另行评估 Claude Managed Agents，让托管服务承担运行循环与部分容错调度。

### 第三方网关：确认路径和计费归属

服务部署在国内时，如果主要顾虑是跨境链路波动、自建转发的维护成本，或人民币结算，可以评估 **Token173**，入口为 **https://token173.net/v1**。是否支持所需模型、Anthropic 或 OpenAI 兼容协议、长连接和本地结算，应以该入口的实际能力及服务条款为准。比较时用同一批请求测超时、首段返回和续轮成功率，并核对请求数据的处理方式与费用明细。

这里继续使用 Anthropic SDK，假设网关支持原生 Messages 接口。该 SDK 会在 `base_url` 后追加 `/v1/messages`，因此示例先从提供的版本化入口提取服务根地址，避免最终路径重复出现 `/v1`。运行前设置 `TOKEN173_API_KEY` 为网关签发的密钥。

```python
import os

import anthropic

endpoint = "https://token173.net/v1"
client = anthropic.Anthropic(
    api_key=os.environ["TOKEN173_API_KEY"],
    base_url=endpoint.removesuffix("/v1"),
)

result = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=2048,
    messages=[
        {
            "role": "user",
            "content": "用 Python asyncio 展示如何调度一组任务，并限制同时执行的任务数量。",
        }
    ],
)

print(result.content)
```

上线前建议验证普通响应、SSE、工具调用续轮以及错误响应是否与应用约定一致。普通文本请求能返回，只能证明该模型和基本路由可用；原生字段是否透传、流式事件是否完整、第三方与官方配额是否采用相同口径，都需要分别确认。

## 给路由规则设定验收条件

先让 Sonnet 承担通用负载，把输入长度、任务结果和重试原因记下来。数据证明长链路任务在 Opus 上更少返工，就为这类任务单设升级条件；确认 Haiku 能稳定完成抽取或分类，再逐步承接高频入口。如果 Fable 要用于容量备援，把共享池耗尽这一情况纳入演练，验证备路能否在时限内完成关键作业。每次调整都应能回答三个问题：结果是否达标、用户等了多久、完成一件事花了多少钱。

## 资料入口

- Anthropic 模型规格：platform.claude.com/docs/en/models/overview.md
- Anthropic 消息协议：platform.claude.com/docs/en/build-with-claude/working-with-messages.md
- Anthropic 中文选型说明：platform.claude.com/docs/zh-CN/about-claude/models/choosing-a-model
- Anthropic 中文 API 入门：platform.claude.com/docs/zh-CN/claude_api_primer
- Token173 接入地址：https://token173.net/v1
