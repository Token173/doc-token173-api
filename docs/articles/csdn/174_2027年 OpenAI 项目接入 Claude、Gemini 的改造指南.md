> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 OpenAI 项目接入 Claude、Gemini 的改造指南

> **摘要**：换掉 OpenAI SDK 的服务地址后，普通问答跑通了，为什么工具调用和用量统计还是会出错？这篇教程从旧项目的调用点入手，拆解 Claude、Gemini 等模型在消息、推理参数与流式事件上的差异，并给出接口分层、网关选型和迁移验收的方法。

> **标签**：人工智能 / gateway / OpenAI SDK / 多模型接入 / 流式工具调用

---

旧项目用 OpenAI SDK 跑得好好的，换一个模型之后，普通问答也能出字，为什么一打开流式工具调用，前端就收到了半截 JSON？遇到这种情况，先别急着重写前端。沿着一次请求往回查：历史消息在哪儿组装，返回事件在哪儿拆包，工具参数又是谁负责拼起来的？这些位置比模型名单更能说明迁移要动多少代码。

### 先盘调用点：哪些地方真的只用改配置？

到 2027 年 1 月，OpenAI Chat Completions 已经是多模型接入中常见的兼容格式。对只做普通问答的项目，可以先拿现有 SDK 做一次替换实验：把默认的 `api.openai.com/v1` 换成兼容服务的 `base_url`，配上该服务签发的 `api_key`，再用目标模型对应的 `model` 值发请求。前两项属于客户端初始化；如果模型名原先就走配置，调用函数本身甚至不用改。

翻代码时，别只搜 `chat.completions.create`。看看历史消息有没有混入业务指令，前端有没有直接读取流里的 `delta`，工具执行器是否拿原始调用 ID 关联结果，账单任务是否写死了 `usage` 的字段。普通问答通过，只说明这条请求能发出去、回复能读回来。只要应用还依赖这些额外约定，就得逐项确认目标端点是否保留了相同的行为。

举个容易遇到的例子：聊天页面发送第一句话之前，会先把用户选择的答复风格写入历史。如果风格要求和用户输入都被塞进 `user` 消息，改接 Claude 后，应按用途区分哪些内容需要放入顶层 `system`，哪些可以作为相邻的同角色消息合并。Anthropic Messages API 可以合并连续的同角色轮次，不能把两条 `user` 挨在一起一概判为 HTTP 400；应检查的是转换后的角色和内容块组合是否满足目标接口要求。Gemini 的原生 `generateContent` 则要把对话转换成 `contents`，并把助手一侧的角色映射到 `model`。

### 同一个开关，能发给所有模型吗？

试着给产品加一个「深度思考」开关，就能看出兼容协议的边界。请求外壳即便都是 Chat Completions，模型接收推理选项的方式也可能不同。Qwen 的相关端点可使用 `enable_thinking`，GLM 和 DeepSeek 的相关兼容端点可通过 `extra_body.thinking` 传入设置，OpenAI 的适用模型使用 `reasoning_effort`。这些字段的适用条件和取值，要按实际模型与端点确认。业务可以表达「希望开启推理」，但由适配器决定怎么传；如果目标模型不支持该能力，也应让调用方知道，而不是悄悄把字段丢掉。

直连时，差异往往表现为下面这样的分支。示例保留了 OpenAI Chat Completions、Claude Messages 和 DeepSeek Chat Completions 三条调用路径；运行前安装 `openai` 与 `anthropic`，并设置目标分支所需的 API Key 和实际模型名。`temperature` 等参数可以在确认模型支持后再加入。

```python
import os

from anthropic import Anthropic
from openai import OpenAI


def convert_to_anthropic_format(messages):
    # 这里只演示纯文本轮次；system 由调用方单独传入。
    converted = []
    for message in messages:
        role = message['role']
        if role not in {'user', 'assistant'}:
            raise ValueError(f'Unsupported role: {role}')
        block = {'type': 'text', 'text': message['content']}
        if converted and converted[-1]['role'] == role:
            converted[-1]['content'].append(block)
        else:
            converted.append({'role': role, 'content': [block]})
    return converted


def chat_direct(model_provider, model, system_prompt, messages):
    chat_messages = [{'role': 'system', 'content': system_prompt}, *messages]
    if model_provider == 'openai':
        openai_client = OpenAI()
        response = openai_client.chat.completions.create(
            model=model, messages=chat_messages
        )
    elif model_provider == 'claude':
        anthropic_client = Anthropic()
        response = anthropic_client.messages.create(
            model=model,
            max_tokens=1024,
            system=system_prompt,
            messages=convert_to_anthropic_format(messages)
        )
    elif model_provider == 'deepseek':
        deepseek_client = OpenAI(
            base_url='https://api.deepseek.com',
            api_key=os.environ['DEEPSEEK_API_KEY']
        )
        response = deepseek_client.chat.completions.create(
            model=model,
            messages=chat_messages,
            extra_body={'thinking': {'type': 'enabled'}}
        )
    else:
        raise ValueError(f'Unknown provider: {model_provider}')
    return response


if __name__ == '__main__':
    result = chat_direct(
        os.environ['MODEL_PROVIDER'],
        os.environ['MODEL_NAME'],
        '请用中文回答。',
        [{'role': 'user', 'content': '什么是 API 网关？'}]
    )
    print(result.model_dump_json())
```

把这个函数放在脚本里，三条路径一目了然。麻烦出现在聊天、摘要和 Agent 各复制一份之后：要接新供应商，三个入口都得改；要修超时或用量采集，还得检查每条路径是否用了同样的处理方式。直连多个 SDK 也意味着同时管理 Bearer Token、API Key 请求头、依赖版本和不同的异常类型。哪天 Messages API 的 `content_block` 有调整，或 Gemini 改动 `generationConfig` 中你依赖的字段，集中维护的转换逻辑只需在对应位置修一次。

### 上线前，为什么要专门测一轮流式工具调用？

文本能边生成边显示，并不能证明工具也能正常执行。OpenAI Chat Completions 通常用 `chat.completion.chunk` 承载增量，客户端从各字段及结束信号判断当前在输出什么；Anthropic 则给出 `content_block_start`、`content_block_delta`、`content_block_stop` 等具名事件；Gemini 的 `streamGenerateContent` 以流式响应携带候选内容及其片段。页面若直接按某家 SDK 对象里的字段判断「正在思考」或「开始回答」，切模型就可能把这两类内容混到一起。

工具这条链路还多一个关联问题。OpenAI 通过 `tool_calls` 的索引区分同一回复中的调用；Anthropic 把 `tool_use` 和 `tool_result` 表示成不同的内容块；Gemini 的调用标识能否直接沿用，要以接口版本和实际响应为准。碰到响应里没有可用 ID 的情况，适配器得生成内部标识，并让工具执行结果能准确回到对应的请求。这个对应关系不能交给前端靠事件到达顺序猜。

验收时可以用一个会返回多段工具参数的请求，同时覆盖流式和一次性响应。检查同一调用的片段是否按顺序归集，结束后是否能得到合法 JSON，多路调用之间是否会串数据。还要模拟连接在参数传完前断开：缓冲区里的半截参数不能触发执行。如果工具有副作用，已执行后的断流也不能靠无条件重放来恢复。工具参数需要在应用侧做 schema 校验；例如走 Anthropic 的 OpenAI SDK 兼容层时，不能依赖 `strict` 为参数结构兜底。

错误和用量也适合放到这一轮验收里。OpenAI 的 `rate_limit_exceeded`、Anthropic 的 `overloaded_error` 和 Google 的 `RESOURCE_EXHAUSTED`，都可能出现在调用受限时，但触发原因并不完全等价。可让适配器结合 HTTP 状态、错误详情和可用的重试提示，向上提供参数错误、额度不足、服务过载、网络异常等统一分类。配额已经耗尽和上游短时繁忙，不该触发同一套重试策略。

用量方面，可以从同一个测试请求核对落库记录。OpenAI 的 `usage.prompt_tokens` 会计入系统消息；Anthropic 的 `input_tokens` 应按其接口的统计口径读取；Gemini 则要检查流式和非流式响应里，用量元数据究竟在何处可读。统一记录字段之后，也要区分「上游没报告用量」和「用量为零」，否则错误的统计很容易被当成成本下降。

### 决定抽一层时，业务和适配器怎么分工？

给业务侧留一个稳定入口，例如 `client.chat(model="reasoning-model", messages=messages)`。这里的 `reasoning-model` 可以是业务使用的逻辑名；它指向哪个实际模型，由路由配置决定。统一入口可以是 Python 或 TypeScript 模块，也可以部署成 HTTP 服务。模块已经能覆盖调用方时，没有必要为了统一调用立刻加一个网络节点。

| 位置 | 接住什么工作 |
| --- | --- |
| 业务代码 | 组织对话、声明所需能力、消费文本和工具事件 |
| 统一接口 | 约定 `model`、`messages`、`temperature`、`max_tokens`、`stream` 等请求字段，以及 `choices` 和归一化的 `usage` |
| 路由 | 将模型名或业务策略解析为供应商与具体模型；可从 `claude-*`、`gemini-*`、`deepseek-*` 的前缀映射做起 |
| 供应商适配器 | 转换消息和推理选项，拼接工具参数，统一流式事件、错误和用量 |
| 上游模型服务 | 按本身的 API 契约处理请求 |

这条边界可以用一个变更来检验：新增一家供应商后，要去哪个目录改代码？如果只是增加适配器与路由映射，旧功能无需认识 `content_block_delta` 或新的错误码。如果连提示词构造、页面渲染、重试逻辑都要加供应商分支，说明接口只统一了函数名，返回行为仍在往外泄漏。成本、延迟或业务标签驱动的动态路由，也可以等基础契约跑稳再做。至于只接了三个兼容模型、既不做流式也不用工具的小项目，一个集中管理的客户端模块通常就够用了。

### 自建还是托管？拿自己的调用链算账

对数据链路控制要求严格，或把调度能力视为业务功能的团队，可以自建统一层。应用请求无需交给额外的托管平台，路由也能按业务需要定制，比如在多智能体编排里纳入成本。对应的工作会落到团队自己身上：协议更新要跟进，错误映射要维护，工具调用和流式路径要持续回归。排期可粗略参考一名高级工程师投入 8 到 12 周做出可用于生产的版本，随后每月预留 20% 到 30% 的工时维护；实际投入取决于要覆盖的接口和能力。

更关心接入速度的团队，可以用托管式 AI API Gateway。以 Token173 为例，OpenAI SDK 的兼容端点可配置为 `https://token173.net/v1`，认证使用该平台的 API Key，再通过平台登记的 `model` 值选择 OpenAI、Anthropic、Google Gemini 或 DeepSeek 等供应商的模型。普通 Chat Completions 调用可沿用原有 SDK。如果项目依赖专属用量字段、错误码或工具约束，则要用实际请求检查网关的输出契约。平台侧承担协议转换，团队仍要评估第三方数据处理、可用性、升级节奏和计费口径。

| 团队或业务场景 | 可以优先验证的选项 |
| --- | --- |
| 个人开发者、小团队快速验证多模型 | 用托管端点跑通现有调用，避免为早期试验单独排适配开发 |
| 有平台工程人员且数据链路约束严格 | 自建接口层，把数据路径、路由和升级节奏握在团队手里 |
| 约 20 到 100 人、希望减轻运维负担 | 评估 LiteLLM 等开源自托管网关，按需要做二次开发 |
| Agent 依赖工具调用 | 两类网关都要验证流式与非流式的工具参数和结果回传 |
| 高并发且首 Token 延迟敏感 | 用相同模型和负载对比直连与经网关的首 Token 时间 |

延迟也不能只看网关有没有多一跳。自建方案额外耗时可把 20 到 40 毫秒作为粗略评估参考，托管路径则还取决于平台与上游之间的网络。压测时把直连和经网关的请求放在同一负载条件下，避免把模型本身的生成等待误算成网关开销。

迁移可以从现有业务里挑一条有代表性的调用开始：先验证普通回复，再沿着同一条链路检查多轮消息、流式工具、错误处理和用量入账。改配置就能满足这些契约的地方，继续用原来的调用方式；需要转换的地方，固定在一个业务看不见的接口后面。这样下一次换模型时，团队可以沿用同一组验收用例，直接看出差异出在接入配置、路由还是适配器。
