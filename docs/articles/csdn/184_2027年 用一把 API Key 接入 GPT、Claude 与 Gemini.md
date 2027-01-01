> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 用一把 API Key 接入 GPT、Claude 与 Gemini

> **摘要**：接入第二家模型时，先检查业务代码是否已经承担鉴权、协议转换和错误判断。本文从一次调用的路径出发，拆解网关密钥、模型路由、SSE 归一化和工具调用，给出可运行的 Python 异步适配示例，并用选型表说明何时自建、何时采购，以及上线前该验证什么。

> **标签**：人工智能 / Python / API网关 / 大模型工程 / SSE

---

如果加一个模型要同时改提示词、重试逻辑和前端的流解析，接入成本就已经渗进了业务。可以从一个验收条件倒推架构：给同一个调用点换模型时，调用方只修改模型别名或路由配置；消息怎么编码、限流怎么识别、数据流如何结束，由统一接入层处理。

这也是一把 API Key 能服务多个模型的前提。密钥签发给应用，权限由统一入口解释。上游如何鉴权、哪些参数能送到哪个模型、失败后是否允许换路，仍要逐项设计。

## 同一把密钥，为什么能切换不同厂商？

因为应用验证的是网关身份，网关再用对应的上游凭据发请求。以 `Token173` 为接入入口时，客户端的 Base URL 可以配置为 `https://token173.net/v1`，通过 OpenAI 兼容 SDK 发起对话调用。`model` 字段负责选择入口支持的模型；具体标识和能力以部署环境的配置及实际接口响应为准。给定这个 Base URL，SDK 会请求 `/v1/chat/completions`，无需在 Base URL 中再拼接一次资源路径。

如果团队自己维护接入层，也可以用相同的分工：应用凭据和上游凭据分开保管。轮换某家厂商的密钥时，修改对应的上游配置即可；吊销某个应用的入口密钥时，也不必同时停掉其他应用。网关密钥应从环境变量或密钥管理服务读取。日志可记录请求 ID、模型和上游错误，但别把认证头写进去。

## 哪些改动表明厂商细节已经漏进业务？

早期只接一个模型，直接用官方 SDK 很自然。等产品要支持用户选模型、做 A/B 测试或根据预算切换模型，调用点里往往会出现 `if model == 'gpt-6.2-sol'` 一类判断。再往后，前端开始为供应商分别解析 SSE，运维脚本保管多套凭据，升级一个 SDK 也可能要回归多条业务链路。

最有代表性的信号是：负责写提示词的函数，开始判断提示词该发给谁。下面是一个可直接运行的反例，其中 Gemini 分支用最小消息体演示问题：

```python
def format_for_gemini(user_input):
    return {'contents': [{'role': 'user', 'parts': [{'text': user_input}]}]}

def build_messages(user_input, model):
    model = model.lower()
    if 'claude' in model:
        return [{'role': 'user', 'content': user_input}]
    if 'gemini' in model:
        return format_for_gemini(user_input)
    return [{'role': 'user', 'content': user_input}]

if __name__ == '__main__':
    print(build_messages('把这段日志整理成排查步骤', 'gemini'))
```

这里同一个函数可能返回列表，也可能返回字典。调用方只要想追加一轮历史消息，就得先判断返回的是哪种结构。把函数拆成两步会更稳：业务先产生带角色的消息，再由适配器生成请求体。系统指令该进消息列表还是独立字段，也由对应适配器决定。一个实用的重构信号是：每次新增模型都得触碰超过三处业务代码。

## 请求从业务走到模型，中间各层应该做什么？

让每一层只做一种决定：业务定义任务，统一契约约定输入输出，路由选择模型，适配器负责与上游通信。请求失败时，由适配器识别供应商错误，路由再按业务约束决定是否切换。

```mermaid
flowchart TD
    A[业务：构造消息与任务要求] --> B[统一接口：校验输入和能力约束]
    B --> C[路由：选择满足条件的模型]
    C --> D[适配器：转换请求并解析响应]
    D --> E[模型服务：接收 HTTP 或 gRPC 请求]
```

例如，应用可以传入 `fast`、`reasoning` 或 `vision`。这些是产品侧的逻辑标识，和实际模型之间的映射由配置维护。路由先筛掉不支持所需能力的候选项，比如无法处理图像或不能产出工具调用的模型，再比较成本、延迟和可用性。这样做还能约束故障转移：收到文本回复并不代表完成了原本要求调用工具的任务。

举个配置例子：分类可以选择 Gemini 4，复杂推理可以配置 GPT-6.2 Luna 或 GPT-6.2 Sol，代码生成可以考虑 DeepSeek V4 Pro 或 DeepSeek V4.1 Flash。这些名称用来演示映射方式，不构成性能排名或在售清单。实际选路时，先确认服务端接受的 `model` 值，再用自己的任务样本测首字延迟、完成率和成本，别根据名称里的 Flash 或 Pro 直接下结论。

## 怎么用 Python 把统一契约和协议适配拆开？

第一段定义应用接口。普通调用返回一条结果，流式调用返回异步迭代器。`finish_reason` 可以暂时为空；流中也未必每片都有用量，因此把结束状态和用量当作可选字段。两个代码块依次放入同一个 Python 3.10 或更新版本的文件。

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import AsyncIterator

@dataclass
class ChatMessage:
    role: str
    content: str

@dataclass
class ChatResponse:
    content: str
    model: str
    usage: dict[str, int] | None = None
    finish_reason: str | None = None
    tool_calls: list[dict] | None = None

class UnifiedChatClient(ABC):
    @abstractmethod
    async def chat(
        self,
        messages: list[ChatMessage],
        model: str | None = None,
        stream: bool = False,
        tools: list[dict] | None = None,
        **kwargs,
    ) -> ChatResponse | AsyncIterator[ChatResponse]:
        ...
```

第二段实现 OpenAI 兼容适配。异步方法内部用 `AsyncOpenAI`，避免在事件循环里做同步网络请求。非流式读取第一条候选结果；流式逐块拆出文本、工具调用片段和结束原因，并处理 `choices` 为空但带用量的帧。示例只暴露单候选契约；需要多候选输出时，先扩展内部响应类型。

```python
import asyncio
import os

from openai import AsyncOpenAI

class OpenAICompatibleAdapter(UnifiedChatClient):
    def __init__(self, base_url: str, api_key: str, default_model: str):
        self.client = AsyncOpenAI(base_url=base_url, api_key=api_key)
        self.default_model = default_model

    async def chat(self, messages, model=None, stream=False, tools=None, **kwargs):
        model = model or self.default_model
        payload = [{'role': item.role, 'content': item.content} for item in messages]
        if tools is not None:
            kwargs['tools'] = tools
        if stream:
            return self._stream_response(payload, model, **kwargs)

        response = await self.client.chat.completions.create(
            model=model, messages=payload, stream=False, **kwargs
        )
        choice = response.choices[0]
        return ChatResponse(
            content=choice.message.content or '',
            model=response.model,
            usage=self._usage(response.usage),
            finish_reason=choice.finish_reason,
            tool_calls=[item.model_dump(exclude_none=True)
                        for item in choice.message.tool_calls or []] or None,
        )

    @staticmethod
    def _usage(usage):
        if usage is None:
            return None
        return {'prompt': usage.prompt_tokens, 'completion': usage.completion_tokens}

    async def _stream_response(self, messages, model, **kwargs):
        chunks = await self.client.chat.completions.create(
            model=model, messages=messages, stream=True, **kwargs
        )
        async with chunks:
            async for chunk in chunks:
                choice = chunk.choices[0] if chunk.choices else None
                delta = choice.delta if choice else None
                yield ChatResponse(
                    content=(delta.content or '') if delta else '',
                    model=chunk.model or model,
                    usage=self._usage(chunk.usage),
                    finish_reason=choice.finish_reason if choice else None,
                    tool_calls=[item.model_dump(exclude_none=True)
                                for item in (delta.tool_calls or [])] or None
                               if delta else None,
                )

async def main():
    adapter = OpenAICompatibleAdapter(
        base_url='https://token173.net/v1',
        api_key=os.environ['TOKEN173_API_KEY'],
        default_model=os.environ['TOKEN173_MODEL'],
    )
    try:
        messages = [ChatMessage(role='user', content='用一句话解释 SSE。')]
        response = await adapter.chat(messages)
        print(response.content)
        chunks = await adapter.chat(messages, stream=True)
        async with_stream_placeholder = None
    finally:
        await adapter.client.close()

if __name__ == '__main__':
    asyncio.run(main())
```

运行前安装 `openai`，设置 `TOKEN173_API_KEY` 和 `TOKEN173_MODEL`。后者填写当前账户可调用的模型标识。示例分别发起普通和流式请求，两次请求各自占用调用额度。生产环境可复用 SDK 客户端和底层连接池，在应用退出时统一关闭。

## 标着 OpenAI 兼容，为什么还要做能力测试？

基础对话请求能够往返，只验证了最常见的一条路径。工具描述、图片输入、推理选项和流式用量都有各自的兼容边界。对接 Claude Sonnet 5.5 所在的 Anthropic 接口时，要检查 `tools` 里的工具描述和参数结构如何转换；接 Gemini 4 Argon 的原生接口时，要分别组织 `contents` 和 `tools`。对 DeepSeek V4 Pro 这类走兼容接口的模型，仍应实测 `finish_reason` 出现的位置、结束前后的附加帧，以及客户端如何判断一轮输出结束。

建议把验收按实际使用的能力拆开：

| 能力 | 应该验收什么 |
| --- | --- |
| 对话 | 系统指令、多轮历史、空文本响应能否正确表示 |
| 流式 | 正文片、结束原因、用量帧和连接关闭能否分别处理 |
| 工具 | 调用 ID 能否关联工具结果；参数拆成多片后能否按顺序拼回 |
| 多模态 | 图片的传入方式及上游拒绝时的错误是否清晰 |
| 扩展参数 | `stream_options` 和模型专属推理参数是生效、被拒绝，还是被静默忽略 |

如果前端需要实时展示正文、推理摘要或工具进度，可以定义 `delta_content`、`delta_reasoning`、`tool_call_delta` 等内部事件，再由各适配器翻译。只有上游确实提供且应用允许展示的内容才发往前端。对于工具参数，适配器可保留索引和调用标识，编排层等片段齐全、校验通过后再执行。模型不支持工具时，可由业务在已有确定性规则的前提下调用本地函数，或者切换到支持工具的模型。

统一接口也可以保留扩展口。公共字段负责基础调用，高级特性经 `extra_params` 或 `provider_options` 传给对应适配器。发生模型回退时，要重新校验这些扩展；静默丢弃一个决定任务行为的参数，可能比直接失败更难排查。

## 上游报错各说各话，重试该听谁的？

业务按统一错误分类决策，排查时仍看原始上游信号。例如，上游可能给出 `rate_limit_exceeded`、`rate_limit_error` 或 `RESOURCE_EXHAUSTED`。适配器需要结合 HTTP 状态、错误正文和可用的重试提示，区分临时限流与额度耗尽，不能见到类似名称就重试。

认证失败先查凭据；上下文超限通常要缩减输入或改选满足长度要求的模型；内容过滤应有明确的业务状态，不能靠循环重试解决。遇到可恢复的服务端故障，才按策略退避或换路。如果流已经向用户发出了文本，自动重试或无提示切换可能产生重复输出；如果工具已经开始执行，还要避免重复执行有副作用的操作。

统一日志可记录请求 ID、逻辑模型名、实际供应商、上游错误码和逐次调用耗时。这样能区分排队时间、首块到达时间与生成完成时间，也能知道一次降级实际调用了几家服务。做用量统计时，要单独计入重试和降级产生的请求。

## 自建适配层和第三方网关，怎么做取舍？

先看请求数据能否交由第三方处理，再算团队每次接入或升级模型要花多少精力。自建能决定数据路径、缓存边界以及何时重试，代价是接口兼容、SSE、工具协议、限流和成本报表都需要有人维护。选择第三方服务，可以缩短多模型接入周期；负载均衡、故障转移和统计是否可用，仍要按所选服务逐项验收。

| 关心的问题 | 应用内自建或自营网关 | 第三方 AI API Gateway |
| --- | --- | --- |
| 初次接通 | 逐家实现、逐家验收 | 先接统一入口，再确认所需模型覆盖 |
| 日常维护 | 团队跟进上游变化和回归测试 | 平台维护通用适配，团队验证业务契约 |
| 数据与凭据 | 团队掌控接入层的数据路径和上游密钥 | 评估中转、日志留存与密钥管理方式 |
| 策略和成本 | 可定制路由、缓存与部署，需承担运维投入 | 受产品功能与计费约束，也要评估迁移成本 |
| 延迟 | 同区域部署时，适配开销可能在毫秒级 | 取决于网关位置、上游路径与连接复用 |

第三方路径有时会以边缘接入额外开销 `10–30 ms` 作为参考，不能把这个区间当成某个平台的实测结果或延迟承诺。评估时，用相同模型和输入分别走直连与网关，比较首块与完整响应的延迟分布；如果网关触发重试或换路，把这些样本单独标记。

只有三个模型、都跑基础对话时，在应用里维护一个小适配器通常就够了。原型团队要快速验证多模型能力，可以评估 `Token173` 这样的统一入口，并保留可替换的 Base URL 与模型映射。对敏感数据有严格约束的团队，可以让核心链路走自营接入，其余场景走第三方，但应由明确的路由规则决定哪些任务可以出域。

## 上线前，哪几次切换最值得演练？

先把 `fast` 指向另一个模型，看业务函数和前端事件处理能否保持不变；再模拟一次限流，确认只会回退到满足任务能力和数据约束的候选项；最后轮换入口密钥，核对应用能否恢复调用、日志能否定位问题。涉及工具的任务，再加一次流中断测试，确认恢复流程不会重复执行工具。等换模型、处理故障和换密钥都能在各自负责的层完成，统一入口才真正降低了维护成本。
