> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 GPT、Claude、Gemini、DeepSeek 接入复盘

> **摘要**：多模型接入跑通后，真正费工的是处理流式工具参数、区分故障类型，以及核对各家用量。本文从一次模型切换该查什么讲起，用 Python 示例说明如何保留现有调用方式，并给出路由、降级和验收清单，帮助团队判断何时自建、何时接入第三方网关。

> **标签**：GPT / 人工智能 / API网关 / 模型路由 / 工具调用

---

接第二家模型时，我会先拿带工具调用的请求做回归。普通问答只能证明请求到达了模型，工具调用却能一次检出几个麻烦：模型返回的参数能否拼完整，断流之后客户端会不会误报完成，发生超时又该由哪一层决定换模型。接口迁移时，光看 HTTP 状态和屏幕上有没有文字，很容易漏掉这些问题。

下面用四类任务走一遍排查：GPT-6.2 Sol 承接复杂代码和 Agent 请求，Claude Opus 5.5 用于代码审查及长任务，Gemini 4 Argon 处理长文档和多模态输入，DeepSeek V4 Flash 用于批量分类与摘要。这些名称用于说明路由配置，不代表任一端点已开放相应模型。正式接入时，模型 ID、能力上限和授权范围要以实际接入方提供的信息为准。

### 聊天能跑通，工具调用为何还会卡住

先抓流式事件。OpenAI 兼容响应里的 `delta.content` 往往是文本增量；工具名称、调用标识和参数则通过工具调用字段到达，参数字符串可能分好几段。Anthropic 的 `content_block_delta` 还要细分事件类型，其中 `input_json_delta` 带的是 `partial_json` 片段。Gemini 的原生 `functionCall` 可以给出结构化参数，但走网关后看到的形态取决于网关如何转换。三条链路的关键差别，在于客户端什么时候可以把某一次工具调用认定为完整。

处理时，为每次调用单独维护一个缓冲区。OpenAI 兼容流里可以用候选项和工具索引区分交错返回的片段，有调用 ID 时一并记录。流还在继续时，文字可以正常显示；等适配器根据上游事件确认该调用收齐后，再解析 JSON 并按工具声明校验参数。流中途断开、索引归属不明、参数不完整，都应作为失败上报。按整条 HTTP 流结束才统一解析虽然省事，但如果上游已给出单个工具块的完成信号，就没有必要让它等到其他输出结束。

再看请求端。`tool_choice` 在一个兼容端点可用，换个端点仍可能因取值或工具声明的结构而返回 400。遇到这种情况，先缩小请求：保留同一组消息，依次加回工具定义、`tool_choice` 和流式调用。这样可以把不支持的参数和响应解析错误分开。对于退款一类写操作，拿到完整参数也不等于可以执行：金额字段必须通过类型校验，字符串不能靠悄悄转型来掩盖契约变化。工具真正返回成功之前，Agent 也不能给用户确认成功。

### 给应用一个稳定的调用入口

早期直接调官方 SDK 很合理。麻烦通常出现在第二家接进来以后：一条代码路径负责拼 `messages`，另一条组装 `contents`；日后再加一个模型，连原本与供应商无关的订单逻辑也开始捕获各家的异常。可以先把这些分支收进客户端工厂。有按能力选模型、跨供应商切换或统一核算的需求时，再把职责拆开。

```text
业务：提交任务及所需能力
  ↓
路由：为任务选择模型和允许的候选项
  ↓
适配：翻译请求、响应和流式事件
  ↓
治理：执行鉴权、限流、超时、重试与审计策略
  ↓
上游：OpenAI / Anthropic / Google / DeepSeek
```

这是职责示意，不代表鉴权一定晚于路由。实际部署时，入口可以先检查 `app_id` 对应的身份和额度，出站环节再对指定供应商实施限流和熔断。业务侧只交任务及能力要求，比如 `reasoning`、`vision` 或 `stream`；路由侧根据成本、可用性及任务硬约束做选择；适配器承担各家协议的差异。审计和用量则要能关联到最终命中的上游，不能只记录业务传入的别名。

下面保留 OpenAI Python SDK 的调用形式，将端点设为 `https://token173.net/v1`。运行前安装 `openai`、设置 `TOKEN173_API_KEY`，并确认目标网关已配置 `reasoning-model` 这个别名且支持示例参数。示例会打印文本和汇总后的工具建议，不会实际调用工具。

```python
import json
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ['TOKEN173_API_KEY'],
    base_url='https://token173.net/v1',
)

messages = [
    {'role': 'user', 'content': '请查询上海的天气。'},
]
tools = [{
    'type': 'function',
    'function': {
        'name': 'get_weather',
        'description': '根据城市名查询天气',
        'parameters': {
            'type': 'object',
            'properties': {'city': {'type': 'string'}},
            'required': ['city'],
        },
    },
}]

calls = {}
response = client.chat.completions.create(
    model='reasoning-model',
    messages=messages,
    stream=True,
    tools=tools,
    tool_choice='auto',
)

with response as events:
    for event in events:
        for choice in event.choices:
            delta = choice.delta
            if delta.content:
                print(delta.content, end='', flush=True)
            for part in delta.tool_calls or []:
                key = (choice.index, part.index)
                call = calls.setdefault(key, {'name': [], 'arguments': []})
                if part.function:
                    if part.function.name:
                        call['name'].append(part.function.name)
                    if part.function.arguments:
                        call['arguments'].append(part.function.arguments)
            if choice.finish_reason == 'tool_calls':
                for key in [k for k in calls if k[0] == choice.index]:
                    call = calls.pop(key)
                    args = json.loads(''.join(call['arguments']))
                    print('\n工具建议：', ''.join(call['name']), args)

if calls:
    raise RuntimeError('响应结束时仍有未完成的工具调用')
```

示例按 OpenAI 兼容事件组装参数；生产环境还要校验工具名和参数结构，并把异常映射为应用能识别的错误。别名背后可以从 GPT-6.2 Sol 切换到 Claude Opus 5.5。应用不必因此重新发布，但配置何时生效取决于网关如何分发变更。切之前应验证两个候选是否满足同一份业务契约，特别是上下文要求、工具协议和可接受的输出长度。样例配置把 128K token 输出和多智能体委托列为 GPT-6.2 Sol 的待核验能力项；即使确认支持，也不要把这些上限自动赋给同一个别名的所有候选。

### 切流评审最该核对的三张账

| 检查项 | 接入时常见的差异 | 合并口径的做法 |
| --- | --- | --- |
| 请求参数 | `temperature` 的范围、默认值因模型而异；长度字段可能约束输入或生成，不宜仅凭名字换算。OpenAI SDK 通过 `stream=True` 发起流式请求，Google GenAI SDK 则可通过 `generate_content_stream` 调用 | 在统一请求里明确长度约束的对象，由适配器翻译；某项控制无法兑现时显式报错 |
| SDK 异常与响应 | OpenAI SDK 有 `AuthenticationError`、`RateLimitError`；Anthropic 和 Google 的异常结构不同。空响应也可能出现于请求没有抛异常时 | 先映射为统一故障类型，再决定是否重试；保留上游状态、请求标识和诊断信息 |
| Token 用量 | OpenAI 常见 `prompt_tokens`、`completion_tokens`，Anthropic 用 `input_tokens`、`output_tokens`，Google 通过 `usage_metadata` 提供统计 | 统一输入、输出两个维度，并保留上游明细；未返回用量时记录缺失，避免按零入账 |

异常归类之后，路由策略才能写清楚。鉴权失败先处理凭证或配置，参数错误先翻请求，限流和上游短时故障才进入各自的退避或熔断逻辑。只读查询遇到超时，可以在剩余时限内转给通过能力检查的备用模型；合同审阅、财务计算即便没有写入动作，若质量要求无法满足，也该暂停或交人工。

退款、下单或改状态还有一个更实际的问题：超时只说明调用端没拿到结果，无法证明操作没发生。遇到这类失败，先查执行状态；结果不明就交给审核或延迟队列，别让备用模型再发一遍。测试里可以专门制造一次工具超时，确认业务不会报成功，也不会把同一个写请求提交给第二个模型。

### 按维护成本决定把网关放在哪儿

只接一两家供应商时，独立客户端加一层工厂往往已经够用。就算已经在调用三个模型，只要协议相近、没有跨供应商容灾，也可以继续用这一做法。多家异构接口同时进入生产，且开始反复实现流解析、错误归类和计量时，才到了专门维护统一接入层更划算的时候。

已有 Kong 或 APISIX 的团队，可以沿用现有身份认证和审计机制，再增加按模型能力选路及上游控制。合规要求禁止请求绕经第三方时，自建也能保住链路控制权。维护预算需要算进模型接口升级、流式协议兼容、限流及计费逻辑；LiteLLM 可以减少启动阶段的开发工作，但它的版本和依赖同样要纳入升级与回归计划。

个人项目或需要尽快试出路由效果的团队，可以用 Token173 这类第三方网关验证现有 SDK 能否直接接入。统一地址只解决入口问题，试用时还要检查密钥轮换和配额如何管理、日志能看到哪些字段、工具片段是否保持顺序。Agent 项目优先验收工具调用和异常断流；并发敏感的业务则应压测出口吞吐，并确认供应商切换时的 SLA 覆盖范围。生产走自建、开发测试走第三方也可行，前提是两边认同同一套别名规则、错误分类和用量单位。

### 上线后怎么判断这层抽象有没有价值

我会在季度评审里问两个问题：新模型能否只改配置就进入验证环境？两次走不同供应商的同类任务，能否在同一张表里核对失败原因和用量？模型价格和能力有变化时，可以提前评估。像 GPT-6.2 Sol 的 2027 年 1 月、Gemini 4 Argon 的 1 月、DeepSeek V4 系列的 1 月这类候选发布节点，应先核实公告与实际可调用状态，再决定是否更新配置，别把月份写进业务分支。

这轮接入的验收点可以落在一次受控切流上：让普通问答、长文档请求和带工具的任务依次通过同一个业务入口，然后主动制造限流和断流。能说明每笔请求去了哪里、为什么切换或停下、工具是否执行、用量如何归账，后续再加模型时，团队才有把握把改动留在路由和适配层。
