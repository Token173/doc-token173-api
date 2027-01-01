> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Gemini 4 Neon 接入手记：先量推理，再换模型

> **摘要**：接入 Gemini 4 Neon，换完模型 ID 只是第一步。思考档位会同时改变响应时间、输出余量与按量费用。本文从一笔请求账单入手，梳理迁移时容易漏掉的默认值、缓存与异步限制，附上 Google SDK 和 Token173 的 Python 调用示例。

> **标签**：人工智能 / Google / Gemini / Python / 模型推理 / API接入

---

把 `gemini-4-neon` 填进配置文件，通常是迁移里最轻松的一步。难的是下一步：同一批回归样本跑完，有些回答更完整了，有些却提前截断，而账单也没按标价差额往下掉。只盯着模型 ID，很容易把几种现象归到模型能力上；把请求配置和用量拿出来对照，才看得清究竟是默认推理档位变了，还是旧的输出预算已经不够用。

按发布资料的口径，Google 于 1 月 18 日推出 Gemini 4 Neon。Argon、Carbon、Hydrogen 在前，Neon 是该系列七周内登场的第四款，位置介于旗舰 Carbon 和轻量 Hydrogen 之间。它沿用 100 万 token 上下文，仅面向付费层，没有免费额度。下文的规格、价格与调用示例均按这一口径整理；接入前应以账户可用模型、当前 SDK 文档和服务端实际返回为准。

### 先把一条请求的账摊开

假设一条请求发送 20,000 个输入 token，未使用缓存，计费输出为 8,000 个 token。按 Neon 每百万输入 3 美元、每百万输出 15 美元的单价，输入花 0.06 美元，输出花 0.12 美元，合起来是 0.18 美元。这里的 8,000 不只是客户端读到的文字，还包括模型在作答前消耗的思考 token。只拿回复正文去估算输出费用，数字自然对不上账单。

`thinking_level` 就是调这部分开销的入口。Neon 接受 `low`、`medium`、`high`、`xhigh`，省略时采用 `high`。档位越高，模型通常会花更多 token 做内部推演；这些用量和可见回复一样，按每百万 15 美元结算。档位因此值得和延迟预算一起管理：简单任务没必要照搬复杂任务的设置，复杂任务则要看多花的推理成本能否换来更高的通过率。

公开基准给了几把不同的尺子。披露的对照结果称，在质量相当的条件下，Neon 的响应速度约为 Carbon 的 3 倍，同等任务的综合成本约为后者的 60%；另一个按默认 `high` 档计算的任务口径里，单任务成本约低 32%。这两个数字不宜混用。Artificial Analysis 的综合智能指数则给最高档 Neon 打了 61 分，排第三，Carbon 得 60 分。榜单可以帮助确定哪些模型值得进测试名单，不能代替自家任务的验证。

账单也有反例。部分对照中，Neon 的输出标价比 Carbon 标准价约低 25%，但特定复杂任务的总输出用量约多 15%。如果拿来对照的是 Carbon 的折扣价，最终支出未必更少。做评估时，我会把高频短指令和长文档任务分开统计，同时看总用量、成功率和重试费用。百万 token 的上下文决定材料能不能放进请求；可调推理档位决定这份材料进来之后，愿意花多少计算资源处理它。

### 迁移时，先检查有没有把旧默认值一起搬过来

从 Carbon 或 Hydrogen 换到 Neon，基础请求结构可以沿用。真正需要逐项核对的是客户端省略了哪些字段，以及服务端用什么默认值补上它们。先把常用配置放在一起看：

| 配置项 | Gemini 4 Neon | Gemini 4 Hydrogen | Gemini 4 Carbon / Argon |
| --- | --- | --- | --- |
| 不传档位时 | `high` | `high` | `medium` |
| 档位上限 | `xhigh` | `xhigh` | `high` |
| 标准输入／输出价（美元／百万 token） | 3.00／15.00 | 1.50／7.50 | 以官方现行阶梯报价为准 |

1. **先固定档位，再做前后对照。** 从 Carbon 或 Argon 迁移，如果旧代码从来不传 `thinking_level`，更换 ID 后会从 `medium` 跳到 `high`。第一轮回归可以给 Neon 显式传 `medium`，便于排除默认档位变化的影响。同名档位不保证跨模型的用量一致，最后仍要看 `usage`。
2. **给可见回复留出空间。** `max_output_tokens` 是思考与作答共用的预算。模板里写死的 `8192` 可能在模型真正开始组织长篇回复前就被大量消耗。如果请求需要产出详细方案或长代码，可以把 `65536` 作为压测时的上限设置，并观察截断是否减少。调大上限只是允许模型生成更多，不代表每次都会用满。
3. **把超长任务从前台请求里拆出来。** 同步和流式请求的单次输出上限都是 `65536` token；改成流式会改变交付方式，不会抬高天花板。确实需要超过该上限时，使用 `background: true`，再轮询接口取回任务结果。调用端应能保存任务标识，区分未完成和失败，避免一次等待超时就重复提交。
4. **重新验证风格控制。** 合法取值范围里的 `temperature`、`top_p`、`top_k` 会被服务端忽略，传入越界值则可能直接收到 HTTP `400`。旧配置里习惯用采样值约束的格式或语气，应改用提示词描述清楚，例如明确要固定字段、证据和输出顺序。
5. **清掉旧的显式缓存引用。** Neon 不走 `cachedContents` 或 `caches.create`，迁移时要把请求里的 `cached_content` 一起移除。提示词超过 `4096` token 后可由服务端隐式处理缓存；是否命中，以返回的用量为准。命中的输入按每百万 token 0.15 美元计费，预算表里可以把这部分和普通输入分列。

### 两条接入路径，用同一组样本验收

走 Google 官方接口时，可以根据部署环境选择 Google AI Studio 或 Vertex AI 并开通计费。下面的最小示例采用 API Key 方式：在运行环境中设置 `GEMINI_API_KEY`；使用 Vertex AI 时，则按所选项目和运行环境配置相应凭据。安装或更新官方 Python SDK：

```bash
pip install -U google-genai
```

```python
from google import genai

client = genai.Client()
interaction = client.interactions.create(
    model="gemini-4-neon",
    input="检查 Go 代码中忽略的错误并给出修改步骤：data, _ := io.ReadAll(r.Body)",
    generation_config={"thinking_level": "medium"},
)

print(interaction.output_text)
print(interaction.usage)
```

先拿短请求确认模型可用、参数被接受、响应里能读到用量，再把调用放入批处理。日均数万次请求的场景，可以把规划、任务拆解和终审留给 Neon，将重复执行交给输入和输出标价均为其一半的 Hydrogen。如果接入环境支持跨模型引用交互，可以尝试用 `previous_interaction_id` 接续任务；先跑一条 Neon → Hydrogen → Neon 的完整链路，确认每一步都能取到所需状态，再把它纳入调度流程。

已有 OpenAI 客户端的团队，也可以用 **Token173** 的兼容端点 `https://token173.net/v1` 做验证。统一入口可以减少多套客户端和账单的维护工作。国内网络表现、支付安排、并发配额、原生协议支持和私有化部署条件，则应按实际开通的服务核对；一次兼容请求成功，只能证明这条调用链路当时可用。

```bash
pip install -U openai
```

将服务密钥存入环境变量 `TOKEN173_API_KEY`，再运行：

```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ["TOKEN173_API_KEY"],
    base_url="https://token173.net/v1",
)

response = client.chat.completions.create(
    model="gemini-4-neon",
    messages=[{
        "role": "user",
        "content": "分析 SELECT id FROM orders WHERE user_id = 42 的索引选择，并说明如何用 EXPLAIN 验证。",
    }],
    extra_body={"thinking_level": "medium"},
)

print(response.choices[0].message.content)
```

这段代码通过 `extra_body` 传递扩展字段。验收时可以用同一份固定输入跑两个档位，对照网关的参数说明、返回用量和结果；还要单独核实思考 token 是否可见、缓存是否单列、后台任务是否另有接口。兼容 Chat Completions 路径，并不等于同时实现了 Google Interactions 的所有行为。

### 最后用线上难题决定档位

我会从线上挑 50 条实际失败或返工的样本，混入长文档抽取、代码审查和多步 Agent 任务，让评审者在不知道模型和档位的情况下判断结果能否交付。模型、档位、延迟、总输出用量和重试次数由调用端单独记录。到算账时，用整批支出除以通过验收的任务数：如果低档更容易返工，这个数字会比单次请求的均价更早暴露问题。

有了样本结果，再把 `thinking_level` 写进各业务线的配置，连同输出预算和允许升级档位的条件一起维护。线上服务如果已经满足质量、响应时间和费用要求，可以把 Neon 留在候选池。若长文档解析、自动化审查或多步任务已在旗舰调用上积累了明显成本，就用这批样本试出一套分流规则。迁移是否值得，最终看的是同一批工作能否交付得更稳，以及每项交付实际花了多少钱。
