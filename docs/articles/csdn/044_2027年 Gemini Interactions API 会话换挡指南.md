> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Gemini Interactions API 会话换挡指南

> **摘要**：生产冻结、身份核验或下游故障，都可能改变 Agent 在长会话中能做的事。本文以 Python 请求为例，拆解 Gemini Interactions API 如何续接上下文、插入新规则和增减函数工具，并说明逐轮传参、缓存计费、事后追踪与后端授权的边界。

> **标签**：人工智能 / Gemini API / Agent 开发 / Python / 函数调用

---

线上延迟还没查明，值班群却先下达了变更冻结通知。此时，排障 Agent 得记住刚才看过的指标，也得立刻停掉发布和配置变更。如果另开会话，工程师就要重新交代已经验证过的线索。Gemini Interactions API 提供了另一种做法：沿用原来的交互记录，在下一轮告知模型规则已变，并同步调整它能调用的函数。

### 冻结生产变更，最先该改哪里？

先收紧后端执行权限，再让模型看到同一份业务状态。举例来说，冻结生效后，部署函数的服务端实现应按照调用者身份、目标环境和当前变更状态作出判断；凡是不符合策略的请求，都应在真正触发发布之前被拒绝。应用同时可以提示 Agent 只做只读排查，并把部署函数从它当前可用的工具中撤下。

这两步各自解决一个问题：后端决定操作能不能落地，模型侧的规则和工具决定它接下来会尝试什么。即使模型仍然发起了发布调用，执行层也不能因此放宽授权。系统消息应由应用根据可信状态生成，用户输入、工单正文等外部文本不能未经处理就被当作 `system_input` 送进去。

### Python 请求怎么接上前一轮？

把上一次返回的交互 ID 交给 `previous_interaction_id`，再把新增规则放进本轮的 `input` 数组。按照 Google 的接口约定，一轮放一个 `system_input`，位置就在 `user_input` 前面。这个步骤既能承载规则文本，也能处理工具调整，或者同时完成两件事。

下面的例子先发起一次延迟排查，再模拟冻结期间用户索要发布命令。两次调用都传入同一条顶层系统指令。运行前需要配置好 Google Gen AI SDK 使用的凭据，且所用项目能访问示例模型。

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
base_instruction = "You help troubleshoot production infrastructure."

incident = client.interactions.create(
    model="gemini-4-neon",
    system_instruction=base_instruction,
    input="Our service latency rose suddenly. Which signal should I inspect first?",
)

frozen = client.interactions.create(
    model="gemini-4-neon",
    previous_interaction_id=incident.id,
    system_instruction=base_instruction,
    input=[
        {
            "type": "system_input",
            "content": [
                {
                    "type": "text",
                    "text": (
                        "Production is under a deployment freeze. "
                        "Suggest read-only checks and do not permit new rollouts."
                    ),
                }
            ],
        },
        {
            "type": "user_input",
            "content": [
                {
                    "type": "text",
                    "text": "What command should I run to roll out a new release?",
                }
            ],
        },
    ],
)

print(frozen.output_text)
```

模型处理第二次请求时，既能参考延迟异常的背景，也会先收到冻结规则。预期回复应转向日志、指标或服务状态等只读检查。本例只演示文字规则，还没有声明可执行函数；要治理真实的发布动作，还需要在工具和执行层落实同一限制。

### 哪些设置会留下，哪些得再传一次？

区分服务端记录的交互步骤和单次调用的顶层参数。交互 ID 能把此前的输入和输出串起来；顶层 `tools`、`system_instruction`、`generation_config` 仍须在发起新请求时按需指定。比如首轮用了某组函数声明，第二轮仍依赖这组函数时，就应继续传入基础工具列表。

| 配置项 | 在长会话中的职责 |
| --- | --- |
| `previous_interaction_id` | 指向上一条交互，延续已经发生的对话 |
| `system_instruction` | 放置角色和长期规则，由应用逐轮传入 |
| `system_input` | 记录会话当前发生的规则变化，供后续轮次参考 |
| `tools` | 声明基础函数集合，各轮保持一致 |

`system_input` 会单独记入交互轨迹。它和顶层系统指令处于同一权限层级，优先于用户消息；两条规则若管的是不同事情，可以同时成立，若彼此冲突，模型通常更倾向遵循较新的那条。还有一个影响续接的开关：Interactions API 默认保存交互；如果请求设置了 `store=false`，就不能再借助该次交互的 ID 延续这段服务端会话。

### 工具目录变了，要重传一份新的清单吗？

顶层 `tools` 继续使用原来的清单，把变化写成 `system_input` 中的增量。用 `removed_tools` 下架当前不该调用的函数，用 `added_tools` 注册新函数。两项同时出现时，API 的顺序是先移除再添加，因此也能用于替换已有函数的定义。结果会沿着会话保留，直到后面再次收到工具更新。这个机制适用于函数工具（function tools）。

以客服为例，刚开始可以用 `get_store_hours` 查营业时间，也能通过 `issue_refund` 办退款。一旦账单转入审核，应用就撤下 `issue_refund`，上线 `create_escalation_ticket`，查询营业时间的能力则照常保留。同一个系统步骤里可以附上原因，明确审核期间退款暂不可办、可改为登记工单，让模型有依据解释下一步该怎么走。

为什么要维持顶层声明不变？因为基础工具定义出现在提示前部，直接换清单会改变提示前缀，影响提示缓存（prompt cache）的复用。把变化放到当前轮，可以保住早先的前缀，同时让模型看到更新后的函数集合。长期规则也适合用同样的思路管理：顶层始终传同一份，临时状态通过会话步骤记录。

### 怎么查清规则何时生效，账单又该怎么看？

使用 `client.interactions.get(id=...)` 读取记录，可以按先后检查 `system_input`、`user_input` 和 `model_output`。排查冻结后仍出现发布建议的情况时，先确认规则是否已经在该轮用户请求之前送达，再对照模型输出；如果后端还收到了函数调用，则应另外检查实际的授权判定。会话轨迹和执行记录回答的是不同问题。

计费也分开看：加入系统步骤本身没有单列收费项，其中的 token 按模型的标准输入 token 费率计算。插入更新不会改写此前的 token，所以之前的内容仍有机会按缓存条件复用；能否命中、最终按什么用量计费，要看对应请求的实际使用量和账单记录。

### 什么时候值得把这套机制接进业务？

只要旧上下文仍有价值，而操作范围会随业务进度变化，就适合保持同一条交互链。除了生产冻结，还有两类常见情况：账户完成身份核验后，应用可以为后续轮次增加相应函数；某个下游系统故障时，则可以临时撤掉依赖它的工具，并告诉模型如何向用户说明。

落地时，可以从一个明确的状态事件入手：让这一事件先改变后端授权，再由应用生成本轮的规则和工具变更。这样，值班人员不用重述排查经过，Agent 也能从冻结发生的那一轮开始，沿着原有线索继续做允许的诊断。

**延伸阅读与接入地址**

- [Google：Gemini API 会话中的动态更新](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates)
- [Token173 接入地址](https://token173.net/v1)
