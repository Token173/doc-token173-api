> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 从 GPT 切到 Claude、Gemini，接口在哪儿掉链子

> **摘要**：多模型接入最容易误判的信号，是普通对话已经跑通。系统指令可能没有按预期生效，工具参数也可能在转发时失去约束。本文从请求、工具回传、流式输出和用量记录四处入手，复盘如何划分业务与适配层的职责，并给出自建或接入托管网关的验收思路。

> **标签**：prompt / 人工智能 / Function Calling / API 网关 / SSE

---

把一个对话功能从 GPT 切到 Claude 或 Gemini，第一轮测试很容易过：发一句话，收到一段看起来正常的回答。真正能看出适配质量的，是第二轮：给模型一条必须遵守的系统指令，让它选工具、分片生成参数，再把工具的失败结果送回去。如果这时候模型开始答非所问，前端提前收尾，或者账单上的用量对不上，单看最终那段回答，几乎找不到是哪一步出了问题。

我会把排查拆成两份：一份看业务送给统一客户端的请求，另一份看适配后真正发往上游的载荷。回程也一样，分别核对上游事件和应用收到的结果。这样能先确定偏差出在请求编码、模型决策，还是响应解码，再决定要不要去改 Prompt。

## 先看回程：能显示文字，不代表一轮已经结束

接流式输出时，最省事的写法是读到文本就追加，碰到一个熟悉的结束标记就关闭连接。这在固定协议下够用，一换上游就会暴露假设。OpenAI Chat Completions 的 SSE 数据里有 `delta`，流尾可见 `data: [DONE]`；OpenAI Responses API 则用 `response.output_text.delta` 这样的具名事件表示文本增量。即使供应商没换，换一套 API 也不能继续按 `delta.content` 取值。

Anthropic 的 Messages API 还多了一层内容块。一轮典型事件按 `message_start → content_block_start → content_block_delta → content_block_stop → message_delta → message_stop` 推进。`content_block_stop` 只说明当前块结束；如果后面还有别的块，收到它就通知前端整轮完成，剩余内容便会被截断。OpenAI 的一个 chunk 和 Anthropic 的一个事件也并非固定一一对应，不能靠改字段名完成转换。

我的做法是让解析器按内容块或工具调用的标识归并片段，再对业务发出几类明确的信号：文本新增、工具参数收齐、整轮完成、整轮失败，以及拿到用量。参数片段在拼完整之前不提交给工具。验收时还要主动模拟连接中断：前端已经展示的文字可以保留，但这轮应当被标成未完成；已经执行过的有副作用工具，也不能因为模型请求重试就再执行一遍。

## 跟一遍工具往返，区分定义、调用和结果

工具接入通常先测定义能否注册，漏测的是结果能否关联到正确的调用。三层数据要分开看：声明说明工具接收哪些参数，调用给出实际参数和调用 ID，结果告诉模型这次调用发生了什么。上游愿意接受工具定义，只证明第一层过了。

| 检查点 | OpenAI Chat Completions | Anthropic Messages | Gemini 原生接口 |
| --- | --- | --- | --- |
| 参数定义放在哪 | `parameters` | `input_schema` | `functionDeclarations[].parameters` |
| 哪些约束要单测 | `strict: true` 对 Schema 有额外约束 | 也有 strict mode，按该接口自己的要求验证 | `parameters` 使用 OpenAPI 风格的 Schema 子集，逐项确认支持范围 |
| 怎么把结果送回模型 | 用 `role: tool` 的消息，通过 `tool_call_id` 关联 | 把 `tool_result` 内容块放进 user 消息，用 `tool_use_id` 关联 | 根据使用的原生接口或兼容入口验证映射，别直接套另一家的消息结构 |

这张表里最容易埋雷的是 Schema 方言。同一个内部工具可以用 JSON Schema 描述，但不能假定序列化之后每家都能等价理解。以 Gemini 的 OpenAPI 风格 `parameters` 字段为例，不该把 `$ref`、`oneOf`、`allOf` 和 `additionalProperties` 当成可直接透传的通用能力；可空字段也要按目标字段的写法映射，例如 `nullable: true`，而不是直接塞入 `type: ["string", "null"]`。如果走的是不同 API 或不同 Schema 字段，应该以该入口的契约和实测结果为准。

比如一个工具用 `oneOf` 描述两套互斥的入参。迁移时先确认目标接口的严格模式是否接受这种结构：OpenAI 的 `strict: true` 也不代表支持任意 JSON Schema，Anthropic 同样有自己的限制。遇到不能表达原约束的入口，可以拆出两个用途更明确的工具，或改成该入口能表达的较平结构，并交由服务端验证互斥关系。若任务明确要求模型在生成阶段就满足某项约束，而目标入口表达不了，路由时就该把它滤掉。悄悄删字段虽然可能让 HTTP 请求成功，却会改变工具契约。

回传失败也是独立用例。Chat Completions 可以在工具消息的 `content` 中写出错误信息；Anthropic 的 `tool_result` 可以用 `is_error: true` 表示失败。内部结果宜单独保留调用 ID、结果内容和失败状态，让适配器决定如何编码。碰到并行调用，尤其要验证成功与失败混在同一轮时，每个结果仍能对上自己的 ID。参数是否合法由工具实现复验，权限和数据访问范围也在执行端拦截；System Prompt 可以告诉模型何时选工具，不能承担这些检查。

## 指令失效时，先检查它到底发到了哪里

系统指令的迁移分两步。先验证它在协议里走对了位置，再验证目标模型执行这条指令的方式是否符合预期。少做第一步，就很容易用加粗和重复来修一个请求体问题。

- **OpenAI Chat Completions**：常见写法是把 `role: "system"` 的消息排在 `messages` 前面。
- **Anthropic Messages API**：系统指令提取到请求顶层的 `system`，对话历史由 user、assistant 消息承载。
- **Gemini**：原生请求使用 `systemInstruction`，字段内容按 Google 的 Content 结构组装。

所谓 OpenAI 兼容，首先描述的是调用方看到的入口。用同一份 SDK 请求不同模型时，后端可能还要重新编码；如果转换层把系统消息降成一条普通用户消息，或者直接漏掉，应用仍可能收到回答。可以用 `prompt-portability` 的 `system-prompt/not-first` 规则做静态检查，尽早发现系统消息出现在 `messages` 非首个位置的可迁移性问题。这个检查能找出输入端的风险，不能代替核验真正发往上游的请求。

载荷位置没错，再来改措辞。旧模型上写得很重的步骤约束，往往是在弥补它当时容易漏做某一步的问题；换到指令遵循更稳定的 Claude 后，原来的强调可能变成逐字执行，模型连本可以省掉的步骤也会坚持做。输出长短、是否主动选工具、什么时候使用子代理，都会受模型默认行为影响。Anthropic 的分模型提示指南和 OpenAI Cookbook 可以用来找排查方向，最后仍应拿同一批用例比较：哪些规则必须遵守，哪些只是期望模型采用的默认做法。

## 把临时分发代码收进适配器

第一版经常是个按模型前缀分发的函数：GPT 沿用输入，Claude 抽走系统指令，再改写工具定义。下面保留这条分发路径，用本地替身展示实际传给客户端的参数，不需要密钥即可运行。示例预设只有一条系统指令，生产代码还需明确如何处理多条指令及其顺序。

```python
from types import SimpleNamespace

def extract_system(messages):
    system = next((m['content'] for m in messages if m['role'] == 'system'), '')
    history = [m for m in messages if m['role'] != 'system']
    return system, history

def convert_tool(tool):
    definition = tool['function']
    return {
        'name': definition['name'],
        'description': definition.get('description', ''),
        'input_schema': definition['parameters'],
    }

def capture_request(**kwargs):
    return kwargs

openai_client = SimpleNamespace(chat=capture_request)
anthropic_client = SimpleNamespace(messages=SimpleNamespace(create=capture_request))

def chat(model, messages, tools=None):
    if model.startswith("gpt-"):
        return openai_client.chat(model=model, messages=messages, tools=tools)
    if model.startswith("claude-"):
        system, msgs = extract_system(messages)
        return anthropic_client.messages.create(
            model=model, system=system, messages=msgs,
            tools=[convert_tool(t) for t in (tools or [])],
        )
    raise ValueError(f'Unsupported model: {model}')

if __name__ == '__main__':
    messages = [
        {'role': 'system', 'content': '使用简体中文回答。'},
        {'role': 'user', 'content': '介绍一下这个工具。'},
    ]
    print(chat('claude-example', messages))
```

这段代码的问题在于它一旦被业务直接依赖，模型名就成了业务的分支条件。接下来还要加 SSE 解码、回传工具结果和错误重试，原先只有几行的分发函数便要同时维护请求和响应两头的协议。改造时可以按下面的边界分工：

1. **业务调用**只表达任务意图，例如用 `reasoning-model` 做推理，或用 `fast-summary` 做摘要。调用方不用选 `systemInstruction`，也不用读取上游的结束事件。
2. **内部契约**固定消息、工具、响应和事件的数据结构。工具可以用 JSON Schema 描述，能力不足时给出可识别的错误；终止原因、用量和失败状态也有自己的字段，避免都塞进文本。
3. **路由和适配**将逻辑名解析为实际后端，由对应适配器完成请求编码和响应解码。新增供应商时，先扩展能力配置和适配器；只有业务确实需要新能力，才考虑扩充内部契约。

业务侧调用可以保留成这样，由运行环境注入已经配置好的统一客户端：

```python
def run_reasoning(client, messages, tools):
    return client.chat(
        model="reasoning-model",
        messages=messages,
        tools=tools,
    )
```

路由表也别只存逻辑名和实际模型名。给每个供应商与模型组合登记协议类型、上下文长度、工具调用、结构化输出和视觉输入等能力；有差异的 Schema 约束、事件类型和错误语义随适配器维护。一次需要工具的请求先看工具能力能否满足，再用健康状态、耗时和成本给候选模型排序。做故障切换时，同样的硬约束要重跑一遍，否则备用模型接住了对话，却接不住下一次工具调用。

## 用量单独对账，预算才不会跟着换模型漂移

不要默认两家 API 的输入 Token 字段含义完全相同。系统指令、工具声明和历史工具调用如何进入输入统计，都需要按具体接口核对。也要分清请求前的预算估算与调用结束后的实报用量：估算用于拦住明显超预算的请求，实报用于归账。测试流式接口时，正常完成和中途断开都要走一遍；没拿到最终用量时，应保留缺失状态，不能把它记成零。

自建方案要自己校准各供应商的口径。托管网关即便提供统一账单，也值得拿少量可复现请求核对流式统计，确认能否按逻辑模型设预算、是否能追溯到实际后端。排查成本波动时，这比只保留一个聚合后的 Token 总数更有用。

## 网关值不值得上，用同一套用例做决定

三个以内的独立调用场景，例如代码生成、摘要和聊天各用一个模型，如果没有跨模型路由或故障切换需求，可以先保留各自的 SDK，只在公共边界做轻量封装。模型超过五个、业务又确实需要在后端之间切换时，维护负担主要取决于是否有人持续跟进协议变更、重试语义和计量校准。数量是估算工作量的线索，调用链有没有共用才是决定因素。

自建路线可以从 LiteLLM 做二次开发，也可以用 Apache APISIX 或 Higress 的 AI 插件起步。路由规则涉及内部编排策略，或者数据必须留在团队控制的边界内，这种路线更容易掌握策略和数据流向。代价是流式边缘行为、错误恢复、用量对账以及故障隔离都要有人长期维护。高并发场景还需实测吞吐和慢后端的影响，不能用一次非流式压测代替。

托管路线可以把常见的协议转换交给网关。以 `Token173` 为评估入口，典型接入方式是将 Base URL 设为 `https://token173.net/v1`，配置 API Key，然后在 `model` 字段填目标模型名。若要统一接入 OpenAI GPT、Anthropic Claude、Google Gemini，以及 DeepSeek、Qwen、GLM 等模型家族，先核对可用模型，再逐个确认系统字段、工具 Schema、流式事件和工具结果的转换边界。统一入口能减少客户端改动，具体功能仍要按模型与接口验收。

我会给自建与托管方案跑同一批样例：一条可观察结果的系统指令，一次包含复杂参数的工具调用，一次工具失败的回传，一次正常的流式完成，再加一次中途断线。Agent 应用优先检查工具和流式事件，高并发服务则补测吞吐与隔离。过了这些用例，再看接上另一个模型时要改哪些文件；如果改动基本落在能力记录和适配器里，原来的业务调用还能照常工作，这一层分离就达到了目的。
