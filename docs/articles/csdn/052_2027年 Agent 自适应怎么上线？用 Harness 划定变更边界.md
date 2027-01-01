> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Agent 自适应怎么上线？用 Harness 划定变更边界

> **摘要**：监管业务允许 Agent 自行提出调整，但上线前必须拿得出证据。本文从工程选型出发，对比 Harness 更新与模型权重升级，拆解七千余个候选仅放行一百余个的仿真结果，并给出留出评估、审批留痕、链式日志与回滚检查的落地方法。

> **标签**：人工智能 / Agent架构 / Harness / 回归测试 / 变更管理

---

建议把 Agent 的自主调整权限限定在运行时 Harness：允许它提出指令、工具路由和流程编排的修改，由发布系统决定哪些改动能生效。模型权重绑定到一个明确版本，升级走独立流程。对受监管的团队来说，这个选择的价值很具体：规则改了以后，评审人能看到改动位置、验证结果和回退目标，再决定要不要发。

假设合规规则 B 更新了，Agent 随即调整了自己的提示词，生产通过率看起来也没掉。此时真正难回答的是：哪些历史案例受影响，谁接受了这个变化，如果明天误报增加该撤回哪一版？哪怕只修改了一行指令，只要绕开了测试与审批，生产就已经进入未经验证的状态。如果这一轮还顺手换了模型权重，排查时连变化来自哪一层都很难区分。

## 两条升级通道怎么选

权重文件当然能比较字节或参数差异，但这些差异通常无法直接映射到业务判断：看到一批浮点数变化，评审人很难据此确认规则 B 的哪个分支受影响。Harness 由文本和代码组成，能把变化呈现为指令行、工具分支或流程节点的差异。两条通道适合不同类型的需求。

| 选型维度 | Harness 发布 | 模型权重升级 |
| --- | --- | --- |
| 适合处理 | 改判定策略、接入已有工具、重排原语与流程 | 学习当前模型缺少的基础能力 |
| 主要评审材料 | 可读 diff、受影响规则、测试结果 | 版本与训练记录、能力评估、发布影响范围 |
| 典型节奏 | 写补丁、验证、发布，按分钟到小时计 | 准备数据、训练、验证，按天到周计 |
| 回退对象 | 上一份已验证的指令与运行配置 | 上一版模型及其兼容配置 |

冻结权重确实给自主改进设了上限。判断这个上限是否碍事，可以先问：模型已经具备的能力，能否通过不同的工具选择、执行顺序或业务约束满足新规则？如果能，就没有必要把一次规则适配变成训练项目。Harness 更新省掉的是重新训练的周期和算力；候选生成、模型推理和评估照样有成本。确实需要新能力时，可以升级权重，但应把它作为单独的发布来验证。

这也解释了为什么运行环境既是治理对象，也是改进入口：当问题来自奖励定义、工具接入或编排方式，先定位对应的环境设置，再把修订放进能审阅、能复测的变更单。评审对象至少要说清三件事：**改了哪一版、用什么证据验证、由谁批准。**

## 看准入实验：候选池大，不代表可发布改动多

研究把流程拆成两层：提案层负责搜索候选，准入门负责筛选，符合条件的版本在部署前留下链式记录。实验用的是模拟 Agent，以及使用种子搜索的提案器（proposer）。这样可以在受控条件下比较大量候选；下面的数字来自仿真，并非线上调用语言模型后统计出的发布结果。

| 观测项 | 报告结果 |
| --- | --- |
| 实验覆盖 | 三类监管重解释、三档严重程度，各配合 10 个种子 |
| 生成的候选 | 7,449 个 |
| 准入并部署 | 144 个，约 1.9% |
| 留出历史表现 | 获准的候选没有出现单例误差上升 |
| 误报表现 | 恢复到实验中的 oracle 参照水平 |

```text
三类规则重解释 × 三档严重程度 × 10 个种子
    -> 7,449 个候选
    -> 通过率门槛 + 留出用例逐项比较
    -> 144 个获准部署（约 1.9%）
```

这组数字给选型带来两个启发。第一，评估环节应当先于人工逐条阅读候选：门禁将七千余个提案压缩到一百余个，评审人才能把时间花在具体 diff 和失败边界上。第二，拒绝率高并不证明所有未入选的提案都有害，它们也可能只是达不到较严格的发布条件。相关技能评测发现，技能在 36.78% 的任务上造成负面影响；这个比例来自另一类实验，不能用来换算这里的通过率，但两者都说明新增内容需要先验证。

门禁同时看两项证据：**候选整体通过率达到预设值，且每条留出用例的误差不高于其基线。** 第二项不能用总体平均值代替。比如，一次更新修正了若干历史误报，同时让一条原先判对的样本变错，汇总得分可能还会上升，但逐条比较会挡住这次更新。这样设计会牺牲一些可发布候选，换来更容易解释的风险边界。留出集始终只是有限样本，放行结果不能推断为未来输入也不会回归。

## 一条上线记录应该能回答什么

建议把审批绑定到具体的候选版本、测试数据版本和基线。批准后、部署前，将记录追加到日志；部署系统再写回执行结果。这样即使发布失败，也能区分「候选获准」与「生产已切换」，避免审计时把两类事件混在一起。

| 审查时要回答的问题 | 建议落库的材料 |
| --- | --- |
| 哪条变动触发了提案？ | 规则标识、触发信号和变更理由 |
| 修改了哪个版本？ | 候选标识、基线版本、完整 diff 或可读取的制品引用 |
| 依据什么认定可放行？ | 留出集版本、通过率、逐例结果和门槛配置 |
| 谁批准，什么时候生效？ | 审批人、审批时间、部署时间、发布版本及执行结果 |
| 出现异常如何判断和恢复？ | 发布前核心指标快照、对比口径、回滚版本 |
| 怎样验证记录没有被替换？ | 前序摘要、本条摘要及独立保存的可信链头 |

哈希链把上一条记录的摘要纳入本条计算。只要验证方持有可信链头，逐条重算就能发现历史内容或顺序与受信版本不符。若文件和链头都留在同一台机器，有写权限的人仍可能重写整条链，或者删去尾部记录。生产系统应把可信锚点放到独立保存的位置，并处理并发追加：两次发布如果同时读到同一个链尾，各自写入的新记录就无法构成一条连续的链。

指标快照也要有明确口径。发布后误报增加时，运维应能找到本次发布前的参照值，以及当时使用的数据窗口和指标定义。日志负责定位变更；真正恢复旧状态，还需要保留对应的 Harness 配置、工具版本与可部署制品。

## 接一个可运行的 Python 准入样例

下面用 OpenAI Python SDK 请求 `https://token173.net/v1`，默认模型标识沿用 `gpt-6.2-sol`，也可通过 `MODEL_NAME` 指定端点实际支持的模型。候选只修改指令文本。每条留出任务在 JSON 中声明检查类型 `equals` 或 `contains`，并保存相同口径下的 `baseline_error`：`0` 表示基线通过，`1` 表示基线未通过。这样无需从 JSON 读取 Python 函数，也能真正逐例比较。输出因为长度限制而截断时，本例将该用例视为失败。

```python
import hashlib
import json
import os
import time

from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("TOKEN173_API_KEY"),
    base_url="https://token173.net/v1",
)

CHAIN_PATH = os.getenv("CHAIN_PATH", "./harness_chain.jsonl")
PASS_FLOOR = float(os.getenv("PASS_FLOOR", "0.9"))
NO_REGRESSION = os.getenv("NO_REGRESSION", "1") == "1"


def matches(text, task):
    expected = task["expected"]
    mode = task["check"]
    if mode == "equals":
        return text.strip() == expected.strip()
    if mode == "contains":
        return expected in text
    raise ValueError(f"未知检查类型: {mode}")


def evaluate(change, tasks):
    if not tasks:
        raise ValueError("留出任务不能为空")
    passed = 0
    regressions = []
    for task in tasks:
        baseline_error = task["baseline_error"]
        if baseline_error not in (0, 1):
            raise ValueError("baseline_error 必须是 0 或 1")
        reply = client.chat.completions.create(
            model=os.getenv("MODEL_NAME", "gpt-6.2-sol"),
            temperature=0,
            messages=[
                {"role": "system", "content": task["system"]
                 + "\n[候选指令]\n" + change["instruction_patch"]},
                {"role": "user", "content": task["input"]},
            ],
        )
        choice = reply.choices[0]
        success = choice.finish_reason != "length" and matches(
            choice.message.content or "", task
        )
        passed += int(success)
        if int(not success) > baseline_error:
            regressions.append(task["id"])
    return {
        "pass_rate": passed / len(tasks),
        "no_regression": not regressions,
        "regressions": regressions,
        "task_count": len(tasks),
    }


def admit(change, eval_result, chain_path=CHAIN_PATH):
    # 单写者示例：读取末条摘要后，追加机器准入结果。
    prev = ""
    if os.path.exists(chain_path):
        with open(chain_path, encoding="utf-8") as stream:
            for line in stream:
                if line.strip():
                    prev = json.loads(line)["hash"]
    record = {
        "at": time.strftime("%Y-%m-%dT%H:%M:%S"),
        "version": change["id"],
        "reason": change.get("reason", ""),
        "diff": change["instruction_patch"],
        "test": eval_result,
        "prev": prev,
    }
    payload = json.dumps(record, sort_keys=True).encode("utf-8")
    record["hash"] = hashlib.sha256(payload).hexdigest()[:16]
    with open(chain_path, "a", encoding="utf-8") as stream:
        stream.write(json.dumps(record, ensure_ascii=False) + "\n")
    return record


def loop(candidates, tasks, chain_path=CHAIN_PATH):
    admitted = []
    for candidate in candidates:
        result = evaluate(candidate, tasks)
        if result["pass_rate"] >= PASS_FLOOR and (
            result["no_regression"] or not NO_REGRESSION
        ):
            admitted.append(admit(candidate, result, chain_path))
    return {
        "candidates": len(candidates),
        "admitted": len(admitted),
        "records": admitted,
    }


if __name__ == "__main__":
    with open(os.getenv("CANDIDATES", "./changes.json"), encoding="utf-8") as stream:
        candidates = json.load(stream)
    with open(os.getenv("TASKS", "./holdout_tasks.json"), encoding="utf-8") as stream:
        tasks = json.load(stream)
    result = loop(candidates, tasks)
    print(f"候选 {result['candidates']} -> 准入 {result['admitted']}")
```

将脚本保存为 `harness_gate.py`。以下是 `changes.json` 的最小输入，用于演示文件格式：

```json
[
  {
    "id": "harness-demo",
    "reason": "统一状态字段的输出格式",
    "instruction_patch": "命中规则时只输出 APPROVED。"
  }
]
```

对应的 `holdout_tasks.json` 如下。这里的基线是演示值；接入实际业务时应先用未修改的 Harness 跑同一批用例，把实测结果与基线版本一起保存。

```json
[
  {
    "id": "holdout-demo",
    "system": "当材料齐全时视为命中规则。",
    "input": "该申请的材料齐全。",
    "check": "equals",
    "expected": "APPROVED",
    "baseline_error": 0
  }
]
```

```bash
python -m pip install openai
export TOKEN173_API_KEY='替换成有效密钥'
python harness_gate.py
```

这个示例只追加机器准入记录，不会部署候选，也不包含人工签批。默认通过率下限是 `0.9`，逐例回归检查默认开启。即使为对照实验关闭强制拦截，日志仍保留实际的回归结果。演示沿用 16 个十六进制字符的摘要；生产应保留完整摘要，另行实现链校验与可信链头的留存。还应锁定模型版本、Harness 基线、评估器和留出集版本，避免接口背后的模型切换后，仍把分数变化归因于指令补丁。

## 外部技能与内部演化分开审，时间线合起来查

外部技能入库时，需要确认技能描述由谁背书、声明是否与实际调用一致，以及多个技能串起来后能否通过联合断言。内部提案则要看 Agent 改了哪段指令、重排了哪些步骤、有没有改写工具调用条件。两类变更的评审材料不同，但都应该关联版本差异、验证证据和审批动作。

两条流程最好共用发布时间线。例如，同一时段先更新了技能包，再改了 Harness 的路由分支，之后才开始出现异常，就能按发布顺序找出实际生效的版本组合。要复现某次变更后的行为，还要从日志关联到当时使用的模型、技能和 Harness 制品；仅靠一串摘要无法还原运行环境。

## 发布前按这张清单验收

| 检查 | 合格的工程表现 |
| --- | --- |
| 写入边界 | 提案器能生成 Harness 补丁，无法直接改生产配置或切换模型版本 |
| 评审对象 | 能打开完整 diff，知道它基于哪一版，以及影响哪些业务规则 |
| 评估隔离 | 搜索候选与准入验证使用不同数据，基线和留出集均可追溯 |
| 量化放行 | 存有通过率阈值及逐条比较结果，审批指向确切的候选版本 |
| 链路校验 | 发布记录可从可信锚点核验，指标快照能用于部署前后对照 |
| 恢复演练 | 能从一条发布记录找到上一份可用制品，并恢复对应的技能与工具配置 |

运行一段时间后，优先盯住两笔成本：一笔是无效候选消耗的评估资源，另一笔是留出集老化导致的比较失真。前者可通过缩小提案范围、改进 proposer 来控制，单纯扩大候选池会增加筛选工作；后者需要对留出集做版本管理，规则更新时保留旧评估口径，标明哪些结果还能横向比较。即使模型版本始终未变，一次指令或路由调整也足以造成行为漂移，所以门禁仍要随每次发布执行。

Harness 方案是否适合你的团队，可以用一条业务变更做验收：让 Agent 针对新规则提交补丁，让评审人用留出证据决定是否放行，再让值班同事根据记录找出回滚版本。三个人能围绕同一份补丁把事情说清，并且能恢复到已知状态，这套自主适配流程才具备上线价值。
