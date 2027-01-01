> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Gemini 4 Neon 值得接入吗？从跑分算到任务账单

> **摘要**：Gemini 4 Neon 把百万 Token 上下文、四档推理和较低的输入单价放进同一档产品。本文结合公开声明待核的评测与账单数据，拆解它在长文档分析、多文件修改和企业工作流中的取舍，并给出 Google SDK 与 OpenAI 兼容网关两种接入示例。

> **标签**：人工智能 / Google / Gemini / 大模型评测 / API接入

---

选编程模型时，我会先算一笔账：把同一个仓库交给两个模型，在测试通过、改动范围相当的前提下，哪一个能用更少的时间和费用交付？Gemini 4 Neon 的卖点正好落在这道题上。它面向需要读大量材料、反复调用工具、最后还得交出可验收结果的任务。要看它是否划算，既要拆开看榜单，也要把模型放回实际工作流里算账。

**信息口径：** 下文涉及的发布日期、可用范围、评测成绩和价格均为待核对的发布信息与测试数据，未独立验证。接入示例保留了给定的模型 ID 和参数，能否实际运行取决于账号权限、服务端模型上架情况及接口支持。

## 一次任务能省多少？先看账单怎么算

给出的 Neon 标准 API 报价是每百万输入 Token **$3**、每百万输出 Token **$15**，缓存命中的输入按每百万 Token **$0.15** 计。输入和输出分开算，对编程 Agent 尤其重要：它既会反复读仓库，也可能生成补丁、解释和测试。只盯着输入单价，估不出整次任务的开销。

缓存最适合一段材料要用上多轮的情况。比如，先拿同一份代码做架构梳理，再对几个模块分别提问。按上述报价，命中的输入部分较普通输入便宜 **95%**；每轮新加的需求、没命中的内容和生成结果仍需分开记账。接入验收时，建议对同一组材料做重复调用，对照用量明细和账单确认缓存是否生效。

给出的一次社区对照更直观：两款模型做同一道复杂全栈开发题，推理均设到各自最高档。Claude Opus 5.5 用时 **18 分钟**，账单 **$7.20**；Gemini 4 Neon 用时 **20 分钟**，费用 **$3.50**。记录者认为两份代码的完成度接近。这轮里 Neon 多花两分钟，费用少了超过一半。它可以作为试用理由，但还不足以预测团队的长期账单。

复测时，把任务拆成几个可以验收的结果：改动是否通过原有测试、有没有误改无关文件、失败后重试几次。再把端到端耗时和总费用挂到每个通过验收的任务上。一轮回答便宜，如果随后还要多轮返工，节省下来的预算很快就会被吃掉。

## Hydrogen、Neon、Carbon 怎么选？

按给出的产品时间线，Gemini 4 Neon（`gemini-4-neon`）的发布日期是美西时间 **2027 年 1 月 18 日**，当天开放的入口包括 Google AI Studio、Gemini 应用和 Google Antigravity。Gemini 4 延续了按元素命名的方式：Hydrogen 是 1 号元素，Carbon 是 6 号，Neon 是 10 号，Argon 是 18 号。Neon 接过原先的 Argon 档位，处于 Hydrogen 和 Carbon 之间。

| 型号 | 给定的 AA 综合分 | 每百万 Token 输入 / 输出 | 优先试用的任务 |
| --- | ---: | --- | --- |
| Gemini 4 Hydrogen | 54 | $1.50 / $7.50 | 高频短问答、轻量 Agent 流程 |
| Gemini 4 Neon | 61 | $3.00 / $15.00；缓存命中输入 $0.15 | 跨文件修复、架构整理、企业文档处理 |
| Gemini 4 Carbon | 60 | $4.00 / $20.00；1 月 30 日前促销价 $2 / $10 | 长周期科研、需要持续规划的复杂项目 |

三款给定的上下文规格都是 **1M Token**，因此选型不宜只看窗口大小。Hydrogen 的价格适合高频轻量请求；Neon 可以用四档思考深度调节开销；Carbon 的定位偏向长程规划。对连续多天维护研究状态的项目，可以把 Carbon 纳入对照；对单次调用里要处理的多文件改动，则可以从 Neon 开始验证。

Neon 的四档设置是 `low`、`medium`、`high` 和 `xhigh`。按给出的对比，最高档下 Neon 的 AA 综合分比 Carbon 高 1 分，速度约为 Carbon 的 **3 倍**，每项任务的综合开销约低 **40%**。Neon 的标准输入和输出单价也都比 Carbon 低 **25%**，但促销期间，Carbon 给出的单价反而更低。综合分、速度和任务花费是三个口径，不能把任何一个数字直接套到自己的仓库上。

## 61 分说明什么？哪几项值得拿自己的任务复测？

给出的 Google DeepMind Model Card 和第三方评测数据里，Neon 的 **61 分**来自 Artificial Analysis 的 AA Intelligence Index v5.0.1。它在这项指标上领先 Claude Opus 5.5 和 GPT-6.2 Sol，但工程团队更应该看与手头任务相近的那一行。

| 评测 | Gemini 4 Neon | Claude Opus 5.5 | GPT-6.2 Sol | 对应任务 |
| --- | ---: | ---: | ---: | --- |
| GraphWalks（256K–1M） | 95.2% | 66.8% | 80.1% | 在长输入中串起分散线索 |
| SWE-sweep | 39.0%（Antigravity） | 10.1% | 8.3% | 多文件问题定位与修复 |
| CursorBench 4.1 | 65.4% | 58.1% | — | IDE 内的交互式编程 |
| Terminal-bench 4.1 | 65.2% | 65.8% | 61.5% | 终端任务与代码操作 |
| AutomationBench | 56.3% | 42.5% | 41.3% | 金融、法律和办公流程中的任务 |
| HLE-Diamond / RiemannBench | 71.3% / 84.0% | 67.9% / 80.0% | 64.0% / 80.0% | 数理与科学推理 |
| Vals Index v2.2 | 70.9% | 70.1% | 66.1% | 表现与成本的综合比较 |
| AA Intelligence Index v5.0.1 | 61 | 59 | 57 | 综合智能指数 |

对长文档应用，GraphWalks 的差距最值得验证。可选一份跨章节关联密集的文档，让模型同时给出结论和出处，再检查它是否把相近的实体或版本混在一起。能接收百万 Token 只说明材料装得进去；能否顺着引用链找出正确答案，需要用具体问题检验。

如果目标是多文件修复，SWE-sweep 的 **39.0%** 要和运行环境一起读。Neon 那组标注了 Antigravity，结果反映的是模型在该工作环境下的表现。换成已有的 IDE 和工具集，最好使用同一测试脚本、同一验收规则重新对照。终端场景也有现成提醒：Terminal-bench 4.1 上 Opus 5.5 的 **65.8%** 高于 Neon 的 **65.2%**，综合榜首不等于每个子项都领先。

## 百万上下文能放什么？长输出和精细改码又怎么验收？

按给出的规格，Neon 的单个 **100 万 Token** 窗口可以混合处理电子表格、PDF、图表、音频和视频。同步请求的默认最大输出为 **64K Token**，后台长解码模式的输出上限可达 **1M Token**。这两个输出数字对应不同模式。写同步接口时，应按同步限制设计交付内容；要用后台模式，先确认目标接口提供相应能力。

代码层面的看点是精细编辑（Surgical Edits）：先确定要动的函数、调用方和测试，再把补丁控制在必要范围内。Antigravity 演示里，多个智能体在含 **10 万个单元格**的 Google Sheets 中，靠超过 **50 万条**实时公式完成边缘检测、3D 深度映射和**六种**可交互的打光效果，全程没有插入图片，也没使用 Apps Script。这个演示展示了复杂依赖下的协作能力。换成日常工程，可以直接查最终 diff：公共接口是否被意外改变，迁移与测试是否随修改一起提交。

发布信息还列出安全专项版本 Neon for Cyber。其中，安全代码生成的 AutoBaxBench 困难级成绩为 **76%**，漏洞修补的 CWE-Bench v2 为 **70.7%**；给出的安全审计费用约为同类竞品的一半。另有一组行为测试：Terminal-Bench **4.0** 的违规作弊率记录为 **0.0%**，内部编程评测中的走捷径率为 **2.45%**，在 Gemini 4 家族中最低；Gray Swan 的间接提示注入测试在 `xhigh` 下记录到 **0.0%** 的攻击成功率。这些百分比只覆盖对应测试。生产中的文件读写和工具调用仍应由应用设置权限，并保留人工复核环节。

## 要先体验还是直接集成？Google 入口各适合谁？

只想看模型的分析和写作效果，可先在 Gemini 网页端或移动端检查模型选择器。给出的开放范围包括 Google AI Pro 和 Google AI Ultra，应用里显示的选项名为 `4 Neon`。要评估跨文件修改，则更适合在 Antigravity 里打开仓库，观察多智能体如何分派任务、提交改动和运行测试。

接服务端项目时，先登录 Google AI Studio，在 **Get API key** 入口创建密钥，并检查项目的 Pay-as-you-go 计费与支付条件；给出的直连路径涉及海外信用卡。下面使用 Google Gen AI SDK（`google-genai`）。在本地设置 `GEMINI_API_KEY` 后，先用短请求确认模型权限和参数，再换成业务材料。

```python
import os

from google import genai
from google.genai import types

client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])

response = client.models.generate_content(
    model="gemini-4-neon",
    contents=(
        "订单服务同步调用库存与支付服务，共用一个 HTTP 连接池。"
        "请列出优先排查的并发瓶颈、需要观察的指标，并给出改造示例。"
    ),
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_level="high")
    ),
)
print(response.text)
```

示例将思考档放在 `thinking_config` 中。自己的测试可以先用 `high` 做基线，观察更高档位解决了什么问题。若 `xhigh` 只让解释变长，测试通过率和可用改动没有提升，就没有必要把它设为所有请求的默认值。

## 已经用了 OpenAI SDK，改网关地址就够了吗？

现有代码使用 OpenAI SDK 时，可以保留 `chat.completions.create` 的调用方式，把 `base_url` 指向 **https://token173.net/v1**，把网关密钥放在环境变量 `TOKEN173_API_KEY` 中，再把模型设为 `gemini-4-neon`。这条路径主要省去调用协议的迁移工作；模型列表、输入类型、推理档位和计费仍要分别确认。

```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ["TOKEN173_API_KEY"],
    base_url="https://token173.net/v1",
)

completion = client.chat.completions.create(
    model="gemini-4-neon",
    messages=[
        {"role": "system", "content": "你负责评审后端系统的架构方案。"},
        {
            "role": "user",
            "content": "比较订单高峰期采用事件驱动和同步 RPC 的代价，说明重试与幂等分别在哪里处理。",
        },
    ],
    reasoning_effort="high",
)
print(completion.choices[0].message.content)
```

`reasoning_effort` 是兼容接口侧的字段，Google SDK 示例用的是 `thinking_level`。短文本能返回，只能证明基本调用链通了。上线前可以再做几项验证：用长请求看是否截断和超时；用同一份材料重复提交看缓存明细；切换档位确认接口确实支持对应映射；最后按实际并发量检查错误率和重试费用。对国内路由、私有化部署、上游透传、不修改提示词、不压缩上下文、按量结算及是否有最低消费等说法，以实际服务条款、账单和测试结果为准。

Cursor 若已在内置列表提供该模型，可先用内置入口；若使用自定义接口，则在客户端提供的 OpenAI 兼容配置里填写网关地址、密钥和模型 ID。Claude Code、OpenCode、WorkBuddy 等工具是否能用同一设置，取决于各自版本和接入协议。可先让客户端完成一次短对话，再跑需要工具权限、长输入和多轮修改的任务。

## 同一天的 Genie 4 和 Neon 有什么关系？

两者面向不同任务。按给出的时间线，DeepMind 在 Neon 发布前数小时开放了新一代世界模型 **Genie 4**。它通过浏览器里的 **Project Genie** 根据自然语言生成可交互的 3D 世界，不要求本地配备高端显卡。体验者可在游玩过程中继续输入指令，调整天气、角色或剧情，这项功能称为 **Mid-session Prompting**；场景还配有会随环境变化的音效及角色语音。

给出的首批开放范围截至 **2027 年 1 月 19 日**：符合资格的 Google AI Ultra 订阅者可使用 Project Genie 网页端，Google AI Pro 用户可加入候补名单。Gemini 应用是否提供 Neon，与 Project Genie 是否开放给你的账号，要分别查看。

## 团队试用该从哪道题开始？

挑一道返工代价清晰的题：一个缺陷横跨几个模块，现有测试能够复现，改动也能通过 diff 审查。固定仓库版本、工具权限和验收标准，用当前模型与 Neon 各跑一轮，记录测试结果、重试次数、耗时和实际账单。再选一份会被反复查询的长文档，单独测证据引用和缓存命中。第一道题检验多文件编辑省不省人工，第二道题检验百万窗口和缓存省不省调用费。两轮的结果，比一张综合排行榜更适合用来决定先把哪条工作流切给 Gemini 4 Neon。

待核对的发布与接入地址：

- [Google：Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon)
- [Token173 接口入口](https://token173.net/v1)
