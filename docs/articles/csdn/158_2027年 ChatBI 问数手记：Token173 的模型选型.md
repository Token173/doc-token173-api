> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 ChatBI 问数手记：Token173 的模型选型

> **摘要**：给 ChatBI 选模型，得从一条问数请求看起：先找相关表，再写 SQL，最后把查询结果交给图表和报告。本文用两个 Python 示例拆解 Token173 的接入过程，说明如何校验结构化输出、拆分推理成本，以及给部门共用的系统设置数据和账单边界。

> **标签**：架构 / 人工智能 / 大数据 / ChatBI / Text-to-SQL / 模型网关

---

问数页面最容易让人产生错觉：输入一句话，过几秒弹出柱状图，看起来整条链路已经跑通。可把问题从「哪个大区卖得最好」换成「2027 年 1 月各大区的销售额和利润分别是多少」，麻烦就来了。日期可能圈错，销售额和利润可能取自不同口径，图表也可能拿着一个结果集中根本不存在的列名。HTTP 请求返回成功，只能说明模型交了卷，不能说明业务答对了。

我习惯先拿一条具体问题做接入评审。沿着它走一遍，看哪些步骤能换模型，哪些必须由应用程序自己兜底。这样再看 API 网关的模型目录，才知道该为复杂推理付费，还是该先把表结构、指标口径和前端契约收拾好。

## 一句话进来，先不要急着跑 SQL

第一步是找表。企业库里同一个「收入」可能对应订单金额、支付流水或财务确认收入；表关系选错了，后面的 SQL 即使语法正确也没用。可以先用 Qwen 3.8 或 DeepSeek-V4 flash 做意图分类和 Schema Linking，从候选里挑出相关的 3–5 张核心表，连同主外键关系、时间字段和必要的指标说明交给下一步。碰到「利润」定义含糊、候选表互相冲突的问题，先补查元数据，必要时向用户确认业务口径。

到了写查询这一步，再把 Claude 5.5 Opus 或 GPT-6.2 Sol 作为复杂场景的候选。评测时，我会把单表筛选、多表关联和不同粒度的汇总分开记。尤其要检查关联后有没有重复计数，以及日期条件是否覆盖了完整季度。光看 SQL 能不能执行，很容易把一条跑得通、算得错的语句归入成功。

第三步才是讲结果。数据库在内网完成计算，应用把脱敏汇总交给吞吐更合适的模型，逐段输出报告。图表则消费已经校验的查询列和配置。这样一来，报告写得慢，图可以先出来；报告里的判断还可以回到查询结果核对。

这套分工省在哪里？主要是输入。每次把全库表结构塞进高阶模型，表一多，Token 账单就跟着涨；先缩小候选范围，高阶调用只消化当前题目所需的上下文。不过路由也会带来额外的一跳：如果业务问题基本都是标准单表查询，就用一组真实题目比较直连和分层方案，看看质量差异是否值得多一次调用。

## 先定验收项目，再看网关和算力

把模型接到同一个 OpenAI 兼容入口，可以减少切模型时的胶水代码。真正影响上线的是：指定模型能不能按要求输出 JSON，流式包能否被客户端完整消费，某条上游通道失败会发生什么，以及月底能否把账对上。下面几项适合放进接入清单。

| 项目形态 | 可以怎么选 | 联调时重点观察 |
| --- | --- | --- |
| 企业 BI、分析 SaaS、多部门问数中台 | 用 Token173 的统一入口组合不同档位的模型，接入基址为 `https://token173.net/v1` | 核对实际可用的模型、国内节点的首字延迟（TTFT）、同模型多通道故障转移、子 Key、模型白名单、额度熔断以及对公结算条件 |
| 表结构规范，或历史指标需要集中跑批 | 把硅基流动的 DeepSeek、通义千问及 Qwen-Coder 系列纳入测试；其服务侧重开源模型推理优化，也可评估专有算力实例 | 用真实批任务测吞吐、失败重试和整批完成时间；单次响应快，不一定意味着跑批更快 |
| 海外部署或早期 MVP | 通过统一接口对比候选模型；涉及供应商级路由时，单独核对服务是否支持按价格或时延选路 | 固定题集、数据库快照和判分规则，记录模型与通道，避免把一次路由波动当作模型质量差异 |
| 低代码原型或轻量查询助手 | 用 Dify、FastGPT、DB-GPT 或 Vanna 等工具对接兼容入口 | 先跑通自定义基址、认证、结构化响应和流式消费；需要文本之外的能力时另做验证 |

兼容协议可以省去一部分接入工作，却不能替代逐模型验收。本文沿用两个具体模型 ID 演示调用；部署前请以实际账号的模型列表和能力说明为准。对交互页面，建议分别记工具往返、数据库耗时、模型首字延迟和整段响应时间。如果慢在多轮 Function Calling 或查库，换一个首字更快的模型未必能改善整条链路。

## 第一个脚本：拿到能校验的查询计划

下面的例子只调用模型，不连接数据库。先安装 `requests`，把网关密钥放进环境变量 `TOKEN173_API_KEY`，再运行脚本。请求关闭流式输出，把 `temperature` 设为 `0.0`，并通过 `response_format` 请求 JSON 对象。这里先检查最基本的结构；业务系统还需要在执行前检查 SQL，在返回图表前检查列名。

```python
import json
import os

import requests

url = "https://token173.net/v1/chat/completions"
headers = {
    "Authorization": f"Bearer {os.environ['TOKEN173_API_KEY']}",
    "Content-Type": "application/json",
}

schema = """
sales_orders：销售订单，每行一笔订单
- order_id VARCHAR：主键
- order_date DATE：订单日期
- region VARCHAR：华东、华南、华北、西南
- category VARCHAR：商品分类
- amount DECIMAL：销售额
- profit DECIMAL：净利润
"""
question = "把 2027 年 1 月的销售额和净利润按大区汇总，画柱状图对照。"
instruction = f"""
你负责起草查询计划。以下是可用的数据库元数据：
{schema}

仅返回一个 JSON 对象，按以下约定填写：
- sql：单条标准 SQL SELECT，用半开区间表达日期范围。
- chart_type：从 bar、line、pie、table 中选择。
- dimensions：维度对应的查询结果列名数组。
- metrics：指标对应的查询结果列名数组，使用 SELECT 的输出别名。
"""
payload = {
    "model": "claude-5.5-opus",
    "messages": [
        {"role": "system", "content": instruction},
        {"role": "user", "content": question},
    ],
    "temperature": 0.0,
    "response_format": {"type": "json_object"},
    "stream": False,
}

response = requests.post(url, headers=headers, json=payload, timeout=30)
response.raise_for_status()
plan = json.loads(response.json()["choices"][0]["message"]["content"])
if not isinstance(plan, dict) or not isinstance(plan.get("sql"), str):
    raise ValueError("查询计划缺少 SQL 字符串")
if plan.get("chart_type") not in ("bar", "line", "pie", "table"):
    raise ValueError("图表类型不受支持")
for field in ("dimensions", "metrics"):
    columns = plan.get(field)
    if not isinstance(columns, list) or not all(isinstance(c, str) for c in columns):
        raise ValueError(f"{field} 必须是列名数组")

print("SQL 草稿：", plan["sql"])
print("图表计划：", json.dumps(plan, ensure_ascii=False))
```

这道题可以用来对拍两个容易漏掉的细节。日期下界取 `2027-01-01`，上界用严格小于 `2027-01-01`；图表维度用 `region`，两个指标的名称应与查询实际返回的别名一致。`json_object` 能约束外层格式，但不会代替字段验证，更不会判断 `SUM` 算的是哪个指标。若前端白屏，先把图表配置和结果集列名放在一起看，通常比继续调提示词更快找到问题。

## 第二个脚本：把汇总交给流式报告

下面用固定样本替代真实查库，脚本可独立运行。样本里的 `yoy` 是额外提供的同比指标；上一个查询计划只请求销售额和利润。接到线上时，如果报表没有同口径的上年数据，就不要凭一个季度的汇总推断同比。对于波动原因，报告可以提出待核查的方向，但证据只有这几行数字时，不能给出归因结论。

```python
import json
import os

import requests

url = "https://token173.net/v1/chat/completions"
headers = {
    "Authorization": f"Bearer {os.environ['TOKEN173_API_KEY']}",
    "Content-Type": "application/json",
}

question = "对比 2027 年 1 月各大区的销售额和利润。"
rows = [
    {"region": "华东", "total_amount": 4520000, "total_profit": 920000, "yoy": "+18.5%"},
    {"region": "华南", "total_amount": 3180000, "total_profit": 610000, "yoy": "+9.2%"},
    {"region": "华北", "total_amount": 2850000, "total_profit": 310000, "yoy": "-4.1%"},
    {"region": "西南", "total_amount": 1950000, "total_profit": 410000, "yoy": "+22.0%"},
]
summary = json.dumps(rows, ensure_ascii=False)
payload = {
    "model": "deepseek-v4-flash",
    "stream": True,
    "messages": [
        {
            "role": "system",
            "content": "用给定汇总写一份简短业务报告。先陈述可核对的发现，再给出核查建议；不要虚构数据或确认未经证实的原因。",
        },
        {"role": "user", "content": f"分析问题：{question}\n汇总样本：{summary}"},
    ],
    "temperature": 0.3,
}

with requests.post(url, headers=headers, json=payload, stream=True, timeout=60) as response:
    response.raise_for_status()
    for raw in response.iter_lines():
        if not raw:
            continue
        line = raw.decode("utf-8")
        if not line.startswith("data:"):
            continue
        event = line[5:].strip()
        if event == "[DONE]":
            break
        if not event:
            continue
        chunk = json.loads(event)
        choices = chunk.get("choices") or []
        if choices:
            text = choices[0].get("delta", {}).get("content")
            if text:
                print(text, end="", flush=True)
    print()
```

注意同一个 `stream` 出现了两次：请求体里的开关告诉服务端逐步发结果，`requests.post` 的参数让客户端边读边处理。循环按常见的兼容接口格式提取 SSE 的 `data:` 行，遇到 `[DONE]` 就退出，并跳过没有可展示文本的事件。接进页面后，还要区分正常结束和中途断流，免得半截文字被保存成完整报告。

## 给数据和账单各画一道边界

SQL 放行由应用和数据库负责。模型侧只接收必要的表名、字段与字典说明；生成的文本先按目标数据库方言解析，检查是否为允许的单条只读查询，再交给内网只读账户。表及列的访问授权、租户数据范围、查询超时和返回行数也都应由执行端约束。送去写报告的是经过脱敏的统计结果，真实订单明细留在企业自己的数据环境。

网关审核是另一件事。对提示内容是否留存、是否用于训练，要查服务条款和实际配置；如有固定出口，可配合 IP 白名单限制来源。即便服务侧有这些能力，应用也应控制发出去的数据粒度，避免把完整查询结果顺手塞进报告提示。

给销售、运营和财务分别配置子 Key，再按部门设置可用模型及月度额度。比较实用的划分方式是让轻量模型承接日常查询，对高阶推理单独设好预算。月底按子 Key 和模型汇总输入、输出 Token，并与账单明细核对；预算告警出现时，也能追查是某类问题调用量升高，还是上下文变长。网关 Key 管的是调用身份和额度，部门能看到哪些业务行列，仍由应用和数据库决定。

上线前，我会把那条季度销售问题再跑一遍：核对表是否找对、查询有没有算重、图表能否读到对应的列、报告里的每个数字能否在汇总里找到，再检查这次调用记到了哪个部门。哪一步过不了，就修哪一步。只有当接口、数据和账单都能沿着这条请求查清楚，模型选型才算真正落到了工程里。
