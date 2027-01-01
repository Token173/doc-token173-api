> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 AI API Gateway多模型接入排坑

> **摘要**：给 Agent 增加长文档、图像理解和低成本问答后，最先拖慢迭代的往往是散落在业务里的模型判断。本文从一段路由代码入手，拆解流式事件、工具调用和错误处理的适配难点，给出分层方案，并说明何时值得自建网关、何时适合采用第三方服务。

> **标签**：人工智能 / Agent / AI API Gateway / 多模型架构 / Python

---

排查多模型应用的维护问题，我会先找一段普通的请求处理代码，看它有没有同时回答三个问题：用户要完成什么任务、这个请求该交给哪个模型、调用失败后怎么办。如果三件事挤在同一个函数里，换模型就很难只改配置。哪怕后端已经封装了 SDK，上层依然要跟着供应商一起变。

## 从一段 Agent 路由看出改动成本

拿一个典型的 Agent 项目做复盘。起初所有对话都交给 GPT-6.2 Luna，团队只有一条调用链。后来要分析长文档，于是加了 Claude Opus 5.5；高频简单问答有成本压力，便引入 DeepSeek V4.1 Flash；图像理解交给 Gemini 4 Argon；为了兼顾国内用户的访问稳定性，还把 Qwen3.8 Flash 纳入备选。这里的型号用于描述项目情境；实际接入时，模型标识与可用能力仍应查验服务目录。

三个月后，入口函数已经开始按用户等级、是否带图和任务复杂度选择具体模型。下面保留这类分发的核心判断，用本地桩函数代替远程请求，便于直接运行。`call_qwen_vl` 表示示例里单独的图像分支，不应与前面提到的文本备选混为一谈。

```python
from functools import partial


def mock_call(model, query):
    return {"model": model, "query": query}


call_gemini-4-argon = partial(mock_call, "Gemini 4 Argon")
call_qwen_vl = partial(mock_call, "Qwen VL")
call_claude_opus = partial(mock_call, "Claude Opus 5.5")
call_gpt-6.2-luna = partial(mock_call, "GPT-6.2 Luna")
call_deepseek_v4_flash = partial(mock_call, "DeepSeek V4.1 Flash")


def estimated_complexity(query):
    # 演示用固定评分；生产环境应接入业务自己的评估逻辑。
    return 0.7


def handle_user_query(query, user_tier, has_image):
    if has_image:
        if user_tier == "premium":
            return call_gemini-4-argon(query)
        return call_qwen_vl(query)

    if user_tier == "premium":
        return call_claude_opus(query)
    if estimated_complexity(query) > 0.7:
        return call_gpt-6.2-luna(query)
    return call_deepseek_v4_flash(query)


if __name__ == "__main__":
    print(handle_user_query("解释这段查询", "standard", False))
```

只看这一个入口，分支还算好懂。等到文档助手和批处理任务各自复制一份，麻烦才显出来：增加候选模型要找齐调用点，版本更新要逐处替换，想看一次请求花了多少 token、在哪个环节变慢，也得先对齐各处的日志。测试人员还要反复验证同一业务场景在不同模型分支下的表现。

另一个容易漏掉的依赖是 Prompt。排查回答质量波动时，先确认实验组改的是模型还是提示词。如果切模型的分支顺手替换了系统提示，即使输出明显变好，也很难判断改进来自哪里。做 A/B 对比时，先记录业务提示词版本；确有必要时，再分别管理各模型的指令变体。把模型名集中到一个 `ModelRouter` 里有帮助，但如果同一个类还在拼业务提示、算配额和处理重试，职责只是搬了家。

## 接口能打通，行为要逐项验

多接一家服务时，我会按请求、流式输出、工具执行、失败处理的顺序核对。这样能区分是连通性出了问题，还是接口接通后仍存在行为差异。

| 检查点 | 常见差异 | 放在接入层的处理方式 |
| --- | --- | --- |
| 客户端和消息格式 | OpenAI Python SDK、Anthropic SDK 与 Google 的 `google-genai` 各有自己的初始化方式和对象结构 | 每家服务由自己的适配器持有客户端；业务只传系统定义的消息对象 |
| 生成参数 | `temperature` 在部分推理模型上可能被忽略；Claude 的 `max_tokens` 和 GPT 的 `max_completion_tokens` 不能仅凭字段名称推断为等价，系统提示的传法也有区别 | 逐项声明支持情况，决定是转换、拒绝，还是按明确规则省略 |
| 流式输出 | OpenAI 的 SSE 数据行带 `data:` 前缀；Claude 有 `content_block_start`、`content_block_delta` 等事件；Gemini 又有不同的分块结构 | 转换为应用能识别的文本增量、工具增量和结束事件，页面不必解析厂商协议 |
| Function Calling | 工具定义可用的 JSON Schema 特性、参数的返回形式，以及工具结果如何回填到下一轮，都可能不同 | 统一工具请求和结果对象，单独验证多轮回填，别只测模型能否返回工具名 |
| 失败处理 | 限流、输入超长、内容过滤和服务不可用，各家的状态码、错误体与重试提示不完全一致 | 归一化错误分类，保留供排查的上游标识，让重试和降级由统一策略决定 |

流式调用尤其值得单独测。请求还没向用户发出任何内容时，可以按策略换一个支持同样能力的候选；如果页面已经收到半段回答，直接切到另一家，用户可能看到重复或断裂的文本。工具调用也有类似问题：流里出现工具参数片段时，不宜立刻执行；应等参数收齐并通过校验。已经执行过有副作用的工具时，重试模型调用也不能顺手再执行一遍。

对于错误处理，也别将所有失败都塞进同一套重试逻辑。限流或暂时不可用，可以结合上游提示和请求时限决定是否重试；输入超过上下文限制时，应先缩减输入或改走容量满足要求的候选。把这些差异放到一处维护，才能从日志判断一次降级是上游故障，还是应用提交了不适合当前模型的请求。

## 用能力描述请求，把厂商选择移出入口

一个实用的切口是改造调用契约。业务传入消息、工具和是否需要流式输出，并为本次任务声明必需能力；路由再从匹配的候选里做选择。分层关系可以写成下面这样：

```text
应用逻辑：准备消息、管理会话、消费回复
  ↓
统一入口：ModelClient.chat() 约定消息、工具和输出形态
  ↓
路由策略：筛选候选、选择实例、决定是否回退
  ↓
协议适配：转换参数、解码事件、归一化响应
  ↓
模型服务：OpenAI / Anthropic / Google / 国产模型
```

统一入口可以从下面这个规模起步。示例使用 Python 3.10 或更新版本，注入的本地函数用于演示普通响应和流式响应两条路径。真实项目可把这个函数替换为路由入口，由它找到适配器并发起调用。

```python
from dataclasses import dataclass
from typing import Callable, Generator


@dataclass
class Message:
    role: str
    content: str


@dataclass
class Tool:
    name: str
    parameters: dict


@dataclass
class ModelResponse:
    text: str


@dataclass
class StreamChunk:
    text: str


class UnifiedModelClient:
    def __init__(self, dispatch: Callable):
        self._dispatch = dispatch

    def chat(
        self,
        messages: list[Message],
        tools: list[Tool] | None = None,
        stream: bool = False,
        **kwargs,
    ) -> ModelResponse | Generator[StreamChunk, None, None]:
        return self._dispatch(messages, tools=tools, stream=stream, **kwargs)


def local_dispatch(messages, *, tools=None, stream=False, **kwargs):
    text = messages[-1].content
    if stream:
        return (StreamChunk(part) for part in text.splitlines(keepends=True))
    return ModelResponse(text)


if __name__ == "__main__":
    client = UnifiedModelClient(local_dispatch)
    messages = [Message("user", "第一行\n第二行")]
    print(client.chat(messages).text)
    for chunk in client.chat(messages, stream=True):
        print(chunk.text, end="")
```

这里的 `Message` 只演示文本；真要承载图像和工具结果，应定义明确的消息内容类型，而不是把一切塞进字符串。`**kwargs` 也需要约束：通用选项由统一入口校验，厂商专有字段放到明确的扩展入口，路由到不支持该字段的候选时应给出清楚的反馈。对于 Claude 的 extended thinking 或 Gemini 的原生多模态输入，这种做法可以让常规调用保持稳定，同时保留使用专有能力的余地。

路由先筛能力，后看成本和延迟。例如，带图请求只能进支持当前输入格式的候选池，在池内再考虑用户配额、模型可用性和负载。简单问答与复杂推理可以走不同的策略，某个候选不可用时则按同一能力要求寻找备选。新增模型时，如果接入协议已覆盖，通常只要登记能力、成本与路由信息；遇到新协议才需要开发适配器。业务确实新增了一种输入或输出需求时，再修改公共契约。

观测也沿这条边界收口。一次业务请求可能在网关里产生多次上游调用，因此既要记录请求整体的耗时和结果，也要能查到每次尝试命中的模型、失败原因与返回的用量。否则，重试后的成功率看起来正常，延迟和成本的变化却很难解释。

## 网关放在哪里，取决于谁能长期维护它

只有两个模型、场景稳定时，一个应用内适配层就可以起步。等多个应用都要切换模型、做灰度、分配租户配额并统一看用量，再考虑把公共部分独立成 AI API Gateway。它在技术栈里的位置和传统微服务网关相近：对上提供稳定接口，对下处理多家上游；AI 场景还要额外面对参数语义、流式事件和工具调用的差异。

| 决策项 | 团队自建 | 使用第三方网关 |
| --- | --- | --- |
| 协议维护 | 自己跟进接口变更，可按业务需求打磨适配与评估流程 | 平台维护覆盖的接口，接入更快；实际支持范围需要验证 |
| 运行职责 | 鉴权、限流、日志、监控和故障处理都由团队承担 | 可利用平台提供的路由、重试、负载均衡与用量统计，具体以服务能力为准 |
| 数据路径 | 可以减少第三方中转环节，上游模型的部署位置仍要单独评估 | 请求经过额外的服务节点，应核对数据处理和合规边界 |
| 成本与定制 | 可控制策略细节，需核算持续开发、人力和运维开销 | 初始开发投入通常较低，长期还要核算服务费及迁移成本 |

个人开发者或小团队做 Agent 验证，可以先用第三方服务检查模型覆盖与切换体验。有数据出域限制、特殊调用流程或专门基础设施团队的项目，更适合优先评估自建；如果数据不能离开指定环境，网关和模型服务两段链路都要符合要求。调用规模很大时，可以把长期服务费与自建的全量开支放在一起算，不必根据单次调用价格提前下判断。

以 Token173（`https://token173.net/v1`）为例，按 OpenAI 兼容接口接入时，可以先选一条现有对话链路验证。对于服务目录已支持、请求字段也适用的模型，对比输出往往只需改请求中的 `model`，无需另写一套 SDK 调用或响应解析。但普通对话通过，并不代表工具、多模态和流式行为也一致。验收时应使用项目实际的请求样本，核对工具参数能否完整还原、图像格式是否接受，以及限流时能否得到足够的诊断信息。验证完再决定哪些需求继续走兼容入口，哪些值得单做适配。

我会把一次模型切换当作最终验收：挑一个已经上线的简单问答场景，只调整路由配置切换候选，观察业务提示是否保持稳定、前端能否按相同契约消费回复、日志能否解释每次上游尝试。只要这次切换还需要改页面解析器或业务处理函数，就顺着调用链继续拆。能把变更收在路由和适配层里，下一次灰度才有机会做成一次可回退的配置操作。
