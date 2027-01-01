> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 WorkBuddy Skill实战：从模型接入到SkillHub上架

> **摘要**：以自动整理会议纪要为主线，拆解 WorkBuddy Skill 从接通模型、匹配用户意图到调用脚本和渲染模板的过程。结合周报示例说明目录与元数据如何编写，并给出七类常见故障的排查方法、边界测试用例和 SkillHub 提交前的权限检查要点。

> **标签**：人工智能 / WorkBuddy / Agent Skills / 大模型API / SkillHub

---

把一份会议转写交给 WorkBuddy，它能总结大意；把这件事做成 Skill，团队才有机会每次拿到结构一致的纪要：已定事项单列，待办有负责人和截止时间，缺失字段明确标注。开发时最值得验证的是三个环节：用户开口时能否命中技能，执行中能否找到所需文件，结果写出来后能否通过格式检查。

SkillHub 已积累逾 7 万项社区技能，总下载次数超过 3000 万。通用任务可以先看看有没有现成工具。如果你要对接团队自己的日志路径、字段定义或交付模板，自建一个小技能往往更便于维护。下面用会议纪要跑通完整链路，再用周报示例解释如何从零搭建。

## 一份会议纪要技能需要哪些文件？

把规则拆到四个位置：`SKILL.md` 负责编排，Python 脚本统一待办字段，规范文档定义排版，模板提供交付物的固定结构。会议纪要示例的包结构如下。

```text
meeting-notes/
├── SKILL.md
├── scripts/
│   └── format_action_items.py
├── references/
│   └── format-spec.md
└── assets/
    └── notes-template.md
```

主文件可以保持在 30 行以内。这里把语音会议的输入明确为已有转写；如果手里只有录音，需先取得转写文本。

```markdown
---
name: meeting-notes
description: Turns meeting transcripts into structured notes. Use when asked to draft meeting minutes, recap a meeting, or list follow-up tasks.
allowed-tools: Read,Write,Bash
---

## Process

1. Open the supplied transcript file or read the text pasted into the conversation.
2. Extract attendees, agenda topics, confirmed decisions, open discussions, and action items.
3. Pass action items as a JSON array on stdin to `python3 scripts/format_action_items.py`, running from the skill directory.
4. Check `references/format-spec.md` and fill `assets/notes-template.md` with the extracted content and formatted action items.
5. Write the completed notes to `./meeting-notes-{YYYYMMDD}.md` in the task workspace.

## Output rules

- List an owner and a deadline for every action item. Write `[TBD]` for each missing value.
- Keep confirmed decisions and unresolved discussions in separate sections.
```

为了让示例可以在本地验证，下面为 `format_action_items.py` 补齐一个实现。它接收 JSON 数组，每个元素包含 `task`，可选填 `owner` 和 `deadline`。缺少任务正文属于输入错误；负责人或日期暂未确定则不阻断生成。脚本只补占位符，不自行推断会上没有确认的信息。

```python
import json
import sys


def clean(value):
    return ' '.join(value.split()) if isinstance(value, str) else ''


def main():
    items = json.load(sys.stdin)
    if not isinstance(items, list):
        raise ValueError('Expected a JSON array')

    lines = []
    for index, item in enumerate(items, start=1):
        if not isinstance(item, dict) or not clean(item.get('task')):
            raise ValueError(f'Item {index}: task must be a non-empty string')
        task = clean(item['task'])
        owner = clean(item.get('owner')) or '[TBD]'
        deadline = clean(item.get('deadline')) or '[TBD]'
        lines.append(f'- {task}｜负责人：{owner}｜截止：{deadline}')
    if lines:
        print('\n'.join(lines))


if __name__ == '__main__':
    try:
        main()
    except ValueError as exc:
        sys.exit(str(exc))
```

在技能目录下可直接用一条命令检查缺字段的行为：

```bash
printf '%s\n' '[{"task":"整理接口改动","owner":"研发组"}]' | python3 scripts/format_action_items.py
```

预期输出一条待办，负责人为研发组，截止栏为 `[TBD]`。`references/format-spec.md` 可以先约定两个规则：决议与待讨论事项各占一节；待办直接使用脚本输出。把下面的骨架存到 `assets/notes-template.md`，由技能替换占位符并写入交付文件。这里的 `##` 是纪要模板自身的标题层级。

```markdown
## 会议纪要

- 参会人：{{attendees}}
- 议题：{{agenda}}

### 已确认决议

{{decisions}}

### 待讨论事项

{{open_discussions}}

### 行动项

{{action_items}}
```

## 为什么模型能聊天，还要单独做接入测试？

聊天验证的是一次问答。Skill 还要处理长输入、读取文件、运行工具并写出结果，多步调用里任意一环出错都会中断任务。可以先用一份简短的转写做测试：确认纯文本问答正常，再在授权范围内让模型读取测试文件、执行格式化并保存输出。这样能分清失败发生在连接层、工具层还是技能本身。

| 接入选择 | 在 WorkBuddy 中怎么配 | 适合怎样的需求 |
| --- | --- | --- |
| 服务商官方接口 | 进入「模型设置（Model Settings）」，选 Anthropic、OpenAI 或 DeepSeek 等受支持的服务商；使用该服务商签发的 `API Key`，保留默认 Endpoint | 希望直接调用官方接口、跟进原生模型能力，且已有可用的网络与支付条件 |
| 自定义兼容接口 | 进入 Custom Provider / OpenAI-Compatible，将 Base URL 填为 `https://token173.net/v1`，配置 Token173 签发的 `API Key`，模型名填写该接口实际提供的标识 | 团队希望从统一入口选用 Claude、GPT 或国产模型，减少分散维护接入配置的成本 |

统一入口适合分配不同任务：架构规划可选擅长推理的模型，批量格式化可选成本更合适的模型。国内网络能否直连、多轮调用能否维持低延迟，拿本地网络和代表性任务测一次更有说服力。并发额度、私有化选项及数据隔离条件，也应以实际服务方案为准。尤其是会议纪要场景，内部转写能否发往所选接口，应在接入时就确认。

遇到连通问题，先核对 Base URL、密钥和模型标识；若问答已通、工具仍不工作，再分别核对所用模型接口支持的能力与 WorkBuddy 的工具权限。别用一次成功的问答替代完整链路测试。

## 用户没提技能名，WorkBuddy 靠什么把它找出来？

靠前置元数据中的 `name` 和 `description`。WorkBuddy 可以分层读取技能文件；决定要不要启用某项能力时，模型先看到的是登记信息。把触发场景放到正文，相当于把筛选条件留给筛选结束之后。

| 层级 | 运行时看到什么 | 什么时候读取 | 体量如何控制 |
| --- | --- | --- | --- |
| L1：发现 | `name`、`description` | 匹配用户意图之前，元数据已在系统上下文中 | 体量很小，约 100 词 |
| L2：执行 | `SKILL.md` 的操作说明 | 选中技能后 | 建议少于 5,000 词；写作时也可参考 500 行、约 5,000 Token 的控制目标 |
| L3：资源 | `scripts/`、`references/`、`assets/` 中被用到的资源 | 流程确实需要时 | 脚本运行本身不进入模型上下文；读入的文档、模板和返回给模型的脚本输出仍占上下文 |

词数和 Token 不是同一种计量单位，控制长度的目的都是让主文件只保留决策和执行顺序。基础目录可以长成这样：

```text
my-skill/
├── SKILL.md        # 登记信息与执行步骤
├── scripts/        # 用代码处理可重复验证的规则
├── references/     # 放需要查阅的规范与字段定义
└── assets/         # 放可直接填充的文件骨架
```

只有 `SKILL.md` 是必需文件。比如一个技能只负责套模板，就不必先建一组空脚本；只有遇到字数统计、正则校验、日期换算或 JSON 转换等适合由程序处理的规则，才在 `scripts/` 下加 Python、JS 或 Shell 文件。稳定输出的前提是脚本给出了明确规则，也处理了坏输入。

数据库 Schema、接口说明和领域约定放进 `references/`。主文件直接写出相对路径，例如 `Refer to references/schema.md`；读哪一份资料应该在步骤中说清楚，避免让 Agent 从一份文档继续追到下一份。把 Markdown 模板、配置样板等放进 `assets/`，运行时填充并另存结果，模板本身可以留给后续任务复用。

## 周报 Skill 从空目录到可调用，要做哪六件事？

可以按需求、资源、编排、验证的顺序推进。周报任务的输入与输出都明确，适合拿来验证本地加载流程。

1. **记录说法。** 找 3 到 5 条真实请求，例如「用这周的日志写一份周报」「帮我归纳本周进度和下周计划」。把共同意图提炼进 `description`，不要只登记一个工具名。
2. **约定输入和输出。** 日志是输入，已完成事项、当前阻塞和下周任务是中间数据，指定路径下的 Markdown 是交付物。周次与日期属于每次变化的参数；固定格式校验适合交给程序。
3. **建立目录。** 在 Bash 或支持花括号展开的 Shell 中运行下面的命令。也可以在 WorkBuddy 对话中使用内置 `skill-creator` 生成初始文件，再按自己的需求调整。

```bash
mkdir -p ~/.workbuddy/skills/weekly-report-generator/{scripts,references,assets}
touch ~/.workbuddy/skills/weekly-report-generator/SKILL.md
```

4. **先把资源做好，再写工作流。** 确认模板字段、参考文件路径，以及脚本怎样接收和返回数据，再用主文件串起它们。写正文时逐条对照实际文件名，能少掉一轮路径排错。
5. **重载并检查登记。** 在客户端运行 `/reload-skills`，或重启客户端。先确认周报技能出现在可用列表，再测试自然语言触发；若列表里没有，优先检查 YAML 缩进、分隔符以及目录名。
6. **用边界输入复跑。** 准备空日志、路径中含特殊字符的文件和缺字段的数据。分别观察能否发现技能、读取输入、给出合理的缺省标记或报错。修正对应文件后重载，用同一批输入复测。

周报的 YAML 可按下面填写。两个 `---` 是前置元数据的边界，正文从第二个分隔符之后开始。

```yaml
---
name: weekly-report-generator
description: Builds weekly status reports from task logs. Use when asked to draft a weekly update or summarize work for the current week.
allowed-tools: Read,Write,Bash
---
```

前置元数据使用五个标准字段：`name`、`description`、`license`、`allowed-tools`、`metadata`。示例未使用的字段可以省略，自定义业务配置则另放文件。`name` 最多 64 个字符，只用小写字母、数字和连字符，首尾不能是连字符，并与文件夹名逐字匹配。取名时，「动作＋对象」更容易读懂，例如 `generate-report` 比 `report` 更具体。

`description` 同时回答两个问题：技能会产出什么，用户说什么时应该调用。`allowed-tools` 则按实际使用列出，例如读写文件需要 `Read`、`Write`，运行脚本才有理由申请 `Bash`，有网页读取步骤时再评估 `WebFetch`。缺少权限会让对应调用受阻，申请过多也会增加上架审查的负担。若周报只执行以下四步、不运行脚本，可以从这份配置去掉 `Bash`。

```markdown
## Runbook

1. Open the task log at `./logs/week-{YYYYWW}.md`.
2. Collect finished work, unresolved blockers, and planned actions for the following week.
3. Insert those entries into `assets/report-template.md`.
4. Write the rendered report to `./output/weekly-report-{DATE}.md`.
```

每条指令尽量从动作开始，并明确作用对象和去向。读、提取、填充、写出都能单独验收；「适当整理」「尽量补全」这类表达不适合承担必须满足的格式要求。

## 七种常见故障，分别该查哪里？

先用症状缩小范围。列表中找不到技能，就从发现和解析查起；能触发却没有成品，再检查执行与资源。

| 现象 | 首先核对 | 修改办法 |
| --- | --- | --- |
| 刷新后列表没有该技能 | 目录名与 `name` 是否有字符差异 | 按同一个标识统一两处，重载后查看列表 |
| 修改元数据后解析出错，或者配置没生效 | 是否加入了标准列表之外的字段 | 只保留五种受支持的字段；业务扩展信息另存 |
| 点名能运行，普通请求却不会启动 | 触发线索是否只出现在正文 | 将判定依据写进 `description`，用同一条请求复测 |
| 功能看起来类似，但系统选错技能 | `description` 是否只罗列名词，没有具体使用场景 | 写出交付物，并加入 `Use when...` 和代表性的请求意图 |
| 输出有时缺一个处理步骤 | 正文是否只描述期望、没明确给出动作 | 改成逐条指令，交代输入、动作及输出位置 |
| 行数、长度或字段格式反复漂移 | 是否完全靠模型遵守硬性约束 | 用 `scripts/` 下的程序生成或校验关键格式 |
| 查到一半遗漏领域规则 | 参考资料是否靠多次跳转才能读全 | 在 `SKILL.md` 中直接链接执行真正需要的每份资料 |

对会议纪要做触发测试时，可以并排试「从转写里提取行动项」和「解释什么是行动项」。前者应进入技能工作流，后者通常只需直接回答。这样能同时发现漏触发和触发范围过宽的问题。

## 上架 SkillHub 前，哪些内容适合自己先过一遍？

确认本地稳定运行后，可通过 SkillHub（`skillhub.tencent.com` / `clawhub.ai`）分享技能。提交前，逐项对照工具声明与脚本行为：用到 `Bash` 的地方是否确实在执行必要脚本，脚本是否发起了未声明的外部请求，技能包中是否误带内部会议样本或密钥。会议纪要的格式化脚本在本地处理输入即可，不需要额外联网。

发布流程中的 `skill-vetter` 会扫描权限和脚本行为。风险为 `MEDIUM` 或更高的条目需要人工复核，`EXTREME` 档不会获准展示。通过审核后，下载情况、更新活跃度和使用者反馈会影响技能排序。

如果准备复用社区技能，可在 LinSkills（`linskills.qiniu.com`）按用途检索。示例包括多模态摘要 Summarize（81.8k 次下载）、Self-Improving Agent（119.4k）和 Tavily 实时搜索（100.6k）。下载符合 WorkBuddy Agent Skills 规范的 ZIP 后，将技能目录放进 `~/.workbuddy/skills/`，确认该目录下直接可见 `SKILL.md`，再执行重载。

最后用一份包含未决议题和缺失截止日期的转写验收：用户只说「帮我整理会议纪要」就能触发，未决议题进入专门的栏目，缺失日期显示 `[TBD]`，结果写到约定路径。这组验收条件也适合留给下一次模板或规则更新，用同一份输入就能判断改动有没有破坏已有行为。
