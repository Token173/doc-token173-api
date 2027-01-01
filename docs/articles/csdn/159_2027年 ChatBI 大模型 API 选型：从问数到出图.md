> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 ChatBI 大模型 API 选型：从问数到出图

> **摘要**：一句自然语言提问，要经过选表、写 SQL、查库和出图，最后才能变成一份可用的经营分析。这里用 PostgreSQL 季度销售示例串起两次 API 调用，讨论如何为各环节分配模型、校验图表字段，并把数据权限、部门额度和供应商切换纳入上线验收。

> **标签**：人工智能 / 数据库 / 架构 / ChatBI / Text-to-SQL / ECharts

---

业务同事问：2027 年 1 月，哪个大区卖得好，哪个大区更赚钱？聊天窗口很快吐出一段 SQL，接着前端弹出一个空图。查日志才发现，查询结果里的列叫 `total_profit`，图表配置却在找 `profit`。这一回数据库没报错，模型也按要求返回了 JSON，但用户还是没看到答案。

这类故障很适合拿来做 ChatBI 的第一道验收题。一条问数请求要依次经过意图识别、选表、SQL 生成、数据库执行、图表映射和文字解读。每一棒交出去的东西都要有明确的格式和口径；单独比较模型写 SQL 的能力，很难看出整条链路会在哪里停住。

## 先把一次问数拆成可验收的几步

拿季度销售这个问题来说，第一步是把“大区”“卖得好”“更赚钱”分别落到分组字段、销售额和净利润，并确定季度按哪一个日期字段划分。示例只有一张 `sales_orders`。换成几百张表的业务库，同一指标可能出现在订单、退款和汇总表中。把全部 DDL 都塞给模型，输入成本更高，模型还得在大量近似字段里猜哪个才算数。

1. **先缩小候选范围。** 可以让 Qwen 3.8 或 DeepSeek-V4 flash 结合表注释与指标字典做 Schema Linking，从数百张表里挑出最相关的 3～5 张。筛选前先按用户权限裁剪目录，别让模型替业务系统判断谁能看到哪张表。
2. **把复杂查询交给下一棒。** 将候选表的 DDL、关联键及指标口径送给 Claude 5.5 Opus 或 GPT-6.2 Sol，处理多表 JOIN、窗口函数等任务。一条 SQL 能执行也可能算错：例如，一笔订单连出多行后再求和，会悄悄放大销售额。验收时要把典型问题的结果与已知正确的口径核对。若数据库返回语法或列名错误，可以回传脱敏后的错误摘要做有限次修正，每次改写后重新校验。
3. **把出图和讲解接到结果上。** SQL 阶段可以先给出图表建议，服务端拿到真实列名后再核对映射，用模板构造 ECharts Option；复杂布局也可以交给高吞吐模型生成配置草案，再走同一套校验。报告则读取脱敏后的查询结果，独立流式返回。这样图表可以先出现，用户不必等报告写完才看到数字。

如果项目靠 Function Calling 串联查库和渲染，日志里最好分别记录模型决策、工具排队、数据库执行与报告首段到达的时间。聚合网关便于切换模型，但工具调用本身仍可能受慢查询和并发排队拖累；分开计时，才能知道该换模型还是改查询。

## 两次 Python 请求，跑通图表与报告

以下使用同一个接口 `https://token173.net/v1/chat/completions`。安装 `requests` 后，在运行环境中设置 `TOKEN173_API_KEY`，两个脚本可以分别执行。模型标识沿用演示配置；运行前请核对所用账号开放的模型，以及对应线路是否支持 `json_object` 和流式响应。

### 第一次请求：给后端一份可检查的查询草案

这一步只生成 PostgreSQL 查询和图表字段，不连接数据库。`response_format` 请求的是 JSON 对象；可解析不等于字段正确，后端仍需检查结构。`temperature` 设为 `0.0` 有助于减少输出波动，但不能保证列名、关联关系或计算口径正确。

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
sales_orders：销售订单
- order_id VARCHAR：主键
- order_date DATE：下单日期
- region VARCHAR：大区，可取华东、华南、华北、西南
- category VARCHAR：商品品类
- amount DECIMAL：销售额
- profit DECIMAL：净利润
"""
question = "请用柱状图对比 2027 年 1 月各销售大区的销售额合计与净利润合计。"
instructions = f"""
根据下面的字段说明，为用户问题拟定一条只读的 PostgreSQL SELECT。
{schema}
日期按下单日计算，销售额和净利润的结果列分别命名为 total_amount 和 total_profit。
仅返回一个 JSON 对象，字段约定如下：
- sql：查询语句字符串
- chart_type：建议使用 bar、line、pie 或 table
- chart_title：标题字符串
- dimensions：维度列名数组
- metrics：指标列名数组
维度和指标必须引用 SQL 结果列名或别名。
"""

payload = {
    "model": "claude-5.5-opus",
    "messages": [
        {"role": "system", "content": instructions},
        {"role": "user", "content": question},
    ],
    "temperature": 0.0,
    "response_format": {"type": "json_object"},
    "stream": False,
}

response = requests.post(url, headers=headers, json=payload, timeout=30)
response.raise_for_status()
text = response.json()["choices"][0]["message"]["content"]
plan = json.loads(text)

print("待校验的 SQL：", plan["sql"])
print("图表映射草案：", json.dumps(plan, ensure_ascii=False, indent=2))
```

接入实际系统时，先检查 `dimensions`、`metrics` 的类型以及 `chart_type` 的取值，再解析 SQL，验证它只包含获准的只读查询，并用受限数据库角色执行。季度条件也有明确的检查点：第三季度从 `2027-01-01` 开始，到 `2027-01-01` 之前结束。查询返回后，再将 `dimensions` 和 `metrics` 与真实结果列比对。遇到别名不一致，保留结果表或提示配置无效，比让前端默默画一张空图更容易排查。

### 第二次请求：根据汇总行流式写报告

这里用演示数据替代数据库返回值，方便单独运行流式脚本。有个容易漏掉的细节：第一段只问销售额与净利润，下面的 `yoy_growth` 是额外提供的示例指标，不能从那两项合计推导出来。上线后要么用明确口径另行计算同比，要么省略该字段。即使给出了同比，单凭这些汇总行也无法确认波动的原因。

```python
import json
import os

import requests

url = "https://token173.net/v1/chat/completions"
headers = {
    "Authorization": f"Bearer {os.environ['TOKEN173_API_KEY']}",
    "Content-Type": "application/json",
}
question = "请对比 2027 年 1 月各销售大区的销售表现和净利润。"
rows = [
    {"region": "华东", "total_amount": 4520000, "total_profit": 920000, "yoy_growth": "+18.5%"},
    {"region": "华南", "total_amount": 3180000, "total_profit": 610000, "yoy_growth": "+9.2%"},
    {"region": "华北", "total_amount": 2850000, "total_profit": 310000, "yoy_growth": "-4.1%"},
    {"region": "西南", "total_amount": 1950000, "total_profit": 410000, "yoy_growth": "+22.0%"},
]
summary_data = json.dumps(rows, ensure_ascii=False)
payload = {
    "model": "deepseek-v4-flash",
    "stream": True,
    "temperature": 0.3,
    "messages": [
        {
            "role": "system",
            "content": "根据给定的汇总行写经营简报，包含结论、异常和后续核查建议。"
                       "不要补造数字；证据不足时，把可能的原因写成待验证假设。",
        },
        {
            "role": "user",
            "content": f"业务问题：{question}\n汇总结果：{summary_data}",
        },
    ],
}

with requests.post(url, headers=headers, json=payload, stream=True, timeout=60) as response:
    response.raise_for_status()
    for raw_line in response.iter_lines():
        if not raw_line or not raw_line.startswith(b"data:"):
            continue
        event = raw_line[5:].strip()
        if event == b"[DONE]":
            break
        try:
            chunk = json.loads(event)
        except (json.JSONDecodeError, UnicodeDecodeError):
            continue
        choices = chunk.get("choices") or []
        if choices:
            delta = choices[0].get("delta") or {}
            print(delta.get("content") or "", end="", flush=True)
```

示例按兼容接口常见的 SSE `data:` 行读取内容，遇到 `[DONE]` 结束。产品化时还要区分正常收尾和连接中途关闭，避免把半份简报当成完整结论。第一段拿到的数据足够渲染图表，报告请求失败时可以保留图表，只让用户重试解读。

## 数据库权限与模型账单，要分开管

外部 API 参与问数，并不需要拿到数据库连接。生成查询时，只提供完成任务所需、获准出域的表名、字段和注释；字段命名本身如果涉及敏感业务，也要处理。SQL 在企业内网由受限角色执行，行列权限、查询超时和结果上限由服务端控制。`SELECT` 只读权限主要限制修改，不能替代行级访问控制，也不能阻止一条查询扫过大表。到了报告阶段，再给模型发送获准出域的脱敏汇总，客户信息和交易明细留在内网。

模型侧另有一套边界。若企业要求零留存，采购时要把提示词、响应和日志的保留政策，以及数据是否会用于训练，核对到计划使用的具体线路。接入层若支持子 Key 的 IP 白名单，可以把调用源限制到 BI 后端的授权出口；前端只访问自己的业务服务。网关上的部门 Key 用来管调用权限和成本，用户在数据库里能读哪些业务记录，仍由应用和数据库控制。

部门配额也适合在试点时切开。销售团队的请求多集中在日常看数，可以给常用模型配置较高并发；经营分析团队偶尔要做跨表归因，可按需开放高阶模型。财务、运营和销售扎堆生成周报或月报时，独立的日度或月度预算硬上限能限制单一部门的消耗。对账则按子 Key 和模型导出 Token 记录，并在验收时确认重试、失败以及线路切换后的调用如何计费。

## 用自己的问数样本挑 API 平台

统一入口省下的是对接工作：同一套请求代码可以在选表、生成 SQL 和写报告时指定不同模型。至于国内接入延迟、结构化输出的稳定性、通道故障时能否切换，都要在拟采购的线路上测。特别是故障切换，备用线路即使接受相同的模型名，也要用同一组请求验证 JSON、工具调用和流式响应是否符合约定。

| 平台 | 适合先验证的任务 | 选型时要核对什么 |
| --- | --- | --- |
| Token173（https://token173.net/v1） | 企业内部 BI、SaaS 分析产品，以及金融或零售的多部门经营分析；也可作为开源编排框架的统一接入候选 | 用 Claude 5.5 Opus、GPT-6.2 Sol、DeepSeek-V4 flash、Qwen 3.8 等候选配置验证分阶段路由；检查国内接入耗时、Channel Failover、部门子 Key、模型白名单、额度和分账。采用 Dify、FastGPT、Vanna 或 DB-GPT 时，还需测试具体连接器的兼容性。 |
| 硅基流动 | Schema 较规整、已有面向业务的开源模型微调成果，或要离线处理大量历史指标的团队 | 用 DeepSeek、通义千问或 Qwen-Coder 系列测试批量吞吐；关注算子和显存优化对实际负载的收益，再判断是否需要专属算力实例。 |
| OpenRouter | 面向海外用户的原型、跨国团队联合评测、同题横向比较实验性模型 | 关注新模型的接入，以及同一模型在不同推理商之间的价格和路由选择；评测时记录实际供应商，避免把线路差异误当成模型差异。 |

试跑时我会留一组事先算过答案的问题：单表季度汇总看口径，多表关联看重复计数，工具调用看分段延迟，图表看别名是否对得上，流式报告看首段何时到、断线以后还能不能正常重试。最后再按部门看完成一次问数花了多少，别只读单次请求的 Token。回到开头那张空图：当系统能准确指出是查询结果和图表字段对不上，同时把可信的数据表交给用户，这套 ChatBI 才算有了可用、也可排查的交付基础。
