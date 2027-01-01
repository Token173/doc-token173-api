> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 GPT Image 生成 SVG：模型与接口怎么配？

> **摘要**：同样是请求 SVG，HTTP 400 可能指向模型能力，也可能只是缺少作者模型。本文用错误响应、请求示例和解码脚本说明如何定位故障，并比较图像生成端点与 Responses 工具的格式限制，解释两份用量的来源，以及怎样处理约五秒的连接中断。

> **标签**：人工智能 / GPT Image / SVG / API调试 / PowerShell

---

需要给设计师交付一个可编辑的 Logo，验收就不能止于 HTTP 200。客户端还得确认拿到的是 SVG 文档，能保存、能打开，路径可以继续编辑。排查时也别先盯着提示词：同一个 `output_format`，放在不同模型和端点上，可能在画图之前就被拦下。

下文将标注日期为 2027-01-01 的测试记录与接入示例分开使用：错误体、耗时和用量用于说明如何判读结果；示例使用 `https://token173.net/v1` 作为 Base URL，不代表这些记录已在该地址复测。上线前，请用自己的账号确认模型可用性、字段支持范围和账单。

## 想拿可编辑的 SVG，应该先选哪条路线？

主要看图形复杂度和交付方式。只要一个几何标识、架构占位图或简单图标，可以让文本模型直接写 SVG，省掉参考图生成环节。对构图有要求，又希望保留容易修改的矢量结构，可以试 GPT-Image-2.6 的 SVG 输出。如果已有一批栅格图要转为矢量，Potrace 或 VTracer 适合放在本地做后处理。

| 比较项 | GPT-Image-2.6 输出 SVG | 文本模型编写 SVG | PNG/WebP 加本地矢量化 |
| --- | --- | --- | --- |
| 适用任务 | Logo、扁平插画、成套图标 | 几何图形、示意图和占位素材 | 已有栅格图，或现有管线只能输出栅格图 |
| 构图与细节 | 先生成参考图，作者模型据此安排比例和层次 | 简单形状容易控制，复杂画面的坐标和比例更容易失准 | 效果随原图变化，渐变和阴影可能被切成许多小块 |
| 后续编辑 | 直接获得矢量元素，节点通常较规整 | 可以直接控制标签、坐标、命名和层次 | 自动追踪产生的节点可能偏多，精修更费工 |
| 接入成本 | 指定图像模型及 `svg.model`，处理 Base64 响应 | 使用文本接口，提取生成的 XML | 生图之后还要运行和维护转换工具 |
| 等待时间 | 记录中的两次成功请求约 12～16 秒 | 可使用文本流式输出，省去等待参考图的时间 | 总耗时包含生图与本地转换 |
| 费用来源 | 参考图用量加作者模型 Token | 文本 Token | 图像生成费用，另有本地处理开销 |

如果选择第一条路线，优先把注意力放在模型、端点和作者模型上。这三个条件都满足之后，再去优化提示词或画质。

## 一个 SVG 请求为什么要填两个模型？

请求顶层的 `model` 负责画参考图，`svg.model` 表示由哪个作者模型把画面组织成 SVG 标记。这解释了两个容易误读的地方：`quality` 调整的是参考图的质量档位；返回结果里有两份用量，分别归到两个生成阶段。

按测试记录对 [OpenAI 图像生成指南](https://developers.openai.com/api/docs/guides/image-generation) 的整理，支持范围指向 GPT-Image-2.6 下的 `gpt-image-2.6-sunburst` 和 `gpt-image-2.6-flare`。下面用前一个型号举例，作者模型选 `gpt-6.2-sol`。`gpt-image-2.6-flare` 在记录中明确拒绝 SVG 请求，附加作者模型也不会改变这个结果。

接口选 `POST /v1/images/generations`，每次请求提交 `n: 1`。这一模式下不要开启流式返回，也不要传 `partial_images` 或 `output_compression`。交付物是静态矢量文档，不能依赖脚本、外部资源或嵌入的位图。`POST /v1/images/edits` 的范围不同：按指南整理，它既不提供 SVG 输出，也不能把 SVG 当作栅格输入送去编辑。即使在 OpenAPI 枚举中见到 `svg`，也要按具体端点核对调用约束。

## 怎样发出一条便于复验的请求？

把测试目标压到最简单：白底上放一个居中的红圆。这样即使只看文件内容，也能用 `rect`、`circle` 和坐标判断是否拿到了预期结果。下面的请求固定输出尺寸和画质，方便后续只改一个变量。

```json
{
  "model": "gpt-image-2.6-sunburst",
  "prompt": "Draw a minimal flat logo: one solid red circle centred on a white background.",
  "n": 1,
  "size": "1024x1024",
  "quality": "low",
  "output_format": "svg",
  "svg": {
    "model": "gpt-6.2-sol"
  }
}
```

在 Windows PowerShell 中用 `curl.exe` 发请求。先写入 JSON 文件，再用 `-d` 读取它，可以避免不同 PowerShell 版本在向原生命令传递内嵌双引号时出现差异。将示例密钥替换为自己的值；`-w` 会显示 HTTP 状态，响应正文仍保存到 `resp.json`。

```powershell
$env:TOKEN173_API_KEY = 'sk-替换为你的密钥'

@'
{
  "model": "gpt-image-2.6-sunburst",
  "prompt": "Draw a minimal flat logo: one solid red circle centred on a white background.",
  "n": 1,
  "size": "1024x1024",
  "quality": "low",
  "output_format": "svg",
  "svg": {"model": "gpt-6.2-sol"}
}
'@ | Set-Content -Path request.json -Encoding Ascii

curl.exe -sS https://token173.net/v1/images/generations `
  -H "Authorization: Bearer $env:TOKEN173_API_KEY" `
  -H 'Content-Type: application/json' `
  -o resp.json `
  -w 'HTTP %{http_code}' `
  -d '@request.json'
```

`curl.exe` 在这里会把 400 的 JSON 也写入文件。因此应先看 HTTP 状态：如果拿到 400，打开 `resp.json` 检查错误字段；拿到 200，再进入解码。

## 两个都是 HTTP 400，怎么知道该换模型还是补字段？

先读 `error.param`，再结合 `error.code` 判断。提示文字可以帮助理解，但客户端若要对这两类失败分别报错，优先使用结构化字段。

对 `gpt-image-2.6-flare`，校验指向 `output_format`：该模型不接受 `svg` 这个取值。只提交格式时耗时 `1.968 s`；补入 `svg.model: gpt-6.2-sol` 后是 `0.872 s`。两个响应体都是 `151 B`，错误内容相同。遇到这种组合，要保留 SVG 就换到支持它的模型；必须保留当前模型，就改用它接受的栅格格式。

```json
{
  "error": {
    "message": "SVG output is not supported for this model.",
    "type": "image_generation_user_error",
    "param": "output_format",
    "code": "invalid_value"
  }
}
```

改用 `gpt-image-2.6-sunburst`，但省略 `svg` 对象，则在 `1.002 s` 收到 `147 B` 的错误体。此时校验已走到必填字段，`param` 直接给出了 `svg.model`。记录将 `message` 里的星号归因于网关对错误文案的遮罩；对调用方而言，只需按 `param` 把 `model` 放进 `svg` 对象，不必猜星号代表什么。

```json
{
  "error": {
    "message": "SVG generation requires '***.model'.",
    "type": "invalid_request_error",
    "param": "svg.model",
    "code": "missing_required_parameter"
  }
}
```

两份响应都给出了明确的参数问题。重复发送同一份请求不会解决它们；后面说的重试，只适用于传输中断等暂时性失败。

## 返回 200 后，如何确认写进磁盘的是矢量图？

从 `data[0].b64_json` 取出内容，按 Base64 解码后保存为 `output.svg`。解码结果是 UTF-8 XML；只改文件扩展名并不能把 Base64 文本变成 SVG，也不该把解码字节交给 PNG 处理流程。

对自动化接入，解析 XML 后检查根元素比直接判断字符串是否以 `<svg` 开头更可靠，因为合法文档可能先写 XML 声明。下面的脚本只用 Python 标准库；它会检查解码结果是否是以 `svg` 为根的 XML，但不做完整的 SVG 规范校验。

```python
import base64
import json
from pathlib import Path
from xml.etree import ElementTree

response = json.loads(Path('resp.json').read_text(encoding='utf-8'))
if 'error' in response:
    raise SystemExit(f"Generation failed: {response['error']}")

svg_bytes = base64.b64decode(response['data'][0]['b64_json'], validate=True)
root = ElementTree.fromstring(svg_bytes)
if root.tag not in {'svg', '{http://www.w3.org/2000/svg}svg'}:
    raise ValueError('Expected an SVG document')

Path('output.svg').write_bytes(svg_bytes)
```

两次成功记录分别耗时 `16.013 s` 和 `12.133 s`，第一次的响应 JSON 约 `940 B`。第一次解码后得到 `238 B` 的 SVG，单次复验得到 `304 B`。文件大小不必完全一致；第一份结果中，白底与红圆分别由独立元素表达：

```svg
<svg viewBox="0 0 1024 1024" xmlns="http://www.w3.org/2000/svg" width="1024" height="1024">
  <title>Red Circle Logo</title>
  <rect width="1024" height="1024" fill="#ffffff" />
  <circle cx="512" cy="512" r="390" fill="#ff0000" />
</svg>
```

成功记录还列出了 `Openai-Organization`、`Openai-Project`、`Openai-Processing-Ms: 9580`、`X-Request-Id` 和 `Cf-Ray` 等响应头，具体标识未公开。这些字段适合用来关联一次请求、协助定位链路；能否交付 SVG，仍应以解码后的文件为准。

## Responses 调不通，和五秒断流是一回事吗？

看客户端有没有收到 HTTP 响应。`/v1/responses` 有一次返回了明确的格式校验错误，在另一组测试里却连响应头都没收到。这两种记录提供的证据不同，不能合并成一句“接口不支持”。

| 调用路径 | 输入组合 | 观察到的结果 | 耗时 |
| --- | --- | --- | --- |
| `/v1/images/generations` | `gpt-image-2.6-flare`，只选 SVG 格式 | HTTP 400，`151 B`，不接受该格式 | `1.968 s` |
| `/v1/images/generations` | `gpt-image-2.6-flare`，SVG 加 `svg.model` | HTTP 400，`151 B`，错误不变 | `0.872 s` |
| `/v1/images/generations` | `gpt-image-2.6-sunburst`，未传 `svg` 对象 | HTTP 400，`147 B`，缺 `svg.model` | `1.002 s` |
| `/v1/images/generations` | `gpt-image-2.6-sunburst`，作者模型为 `gpt-6.2-sol` | 首次 TLS EOF；重试 HTTP 200，解出 `238 B` | `5.027 s` / `16.013 s` |
| `/v1/images/generations` | 上一组参数单次复验 | HTTP 200，解出 `304 B` | `12.133 s` |
| `/v1/responses` | `gpt-6.2-sol` 调用 `image_generation`，图像模型为 `gpt-image-2.6-flare` | 连续 3 次零字节 TLS EOF，无法判断格式校验结果 | 约 `5.00 s` |
| `/v1/responses` | `gpt-6.2-sol` 调用 `image_generation`，图像模型为 `gpt-image-2.6-sunburst-c` | HTTP 400，格式只允许 `png` 和 `jpeg` | 约 `0.8 s` |

Responses 那次 400 指向 `tools[0].output_format`，完整信息为 `Invalid value: 'svg'. Supported values are: 'png' and 'jpeg'.`。这次调用的白名单没有 `webp` 和 `gif`，也没有 SVG。同轮 `GET /v1/models` 返回的 34 个模型中未列出 `-c` 后缀型号。因此，这个错误能说明当时的工具参数被拒，不能用来推断该后缀模型已开通，或推断所有 Responses 渠道都有相同限制。

另外，首次完整 SVG 请求在 `5.027 s` 遇到 `SSL: UNEXPECTED_EOF_WHILE_READING`，没收到响应头或正文；间隔两秒重试后，请求在 `16.013 s` 成功。同期模型列表和参数错误都能很快返回，说明连接并非一直不通，但无法凭这些数据判定究竟是哪一层切断了连接。生产客户端可为传输异常设置有限次数的退避重试，并记录耗时和请求 ID（若已收到）。客户端收到零字节也不能证明服务端没有开始生成，批量任务要把重复请求的成本考虑进去。

## 为什么有两份用量，能直接从响应读出扣费吗？

可以从响应区分两个阶段，但这两份数据都不是扣款金额。`usage` 对应参考图：输入共 `88` Token，均为文本；输出 `824` Token，均为图像。`svg_usage` 对应作者模型 `gpt-6.2-sol`，输入 `1597`、输出 `83`、推理 `0`，总量 `1680`。参考图的总量是 `912`，它和作者模型的总量属于不同计价项。

```json
{
  "output_format": "svg",
  "quality": "low",
  "size": "1024x1024",
  "svg_usage": {
    "input_tokens": 1597,
    "model": "gpt-6.2-sol",
    "output_tokens": 83,
    "reasoning_tokens": 0,
    "total_tokens": 1680
  },
  "usage": {
    "input_tokens": 88,
    "input_tokens_details": {
      "image_tokens": 0,
      "text_tokens": 88
    },
    "output_tokens": 824,
    "output_tokens_details": {
      "image_tokens": 824,
      "text_tokens": 0
    },
    "total_tokens": 912
  }
}
```

记录没有在 `/dashboard/billing/usage` 核对最终金额，不能根据这份 JSON 报出单张价格。指南整理也未列出可填入 `svg.model` 的完整名单。如果要换作者模型，先按 `n: 1`、`quality: "low"` 跑一张，同时检查文件能否解析、`svg_usage.model` 是否回显所选型号。`gpt-image-2.6-flare` 虽列在指南的支持范围中，但和 `gpt-image-2.6-sunburst`、`gpt-image-2.6` 一样，没有这里的付费调用记录可供对照。

## 接进生产前，最后要验哪几件事？

做 Logo 或扁平插画时，可以用 `gpt-image-2.6-sunburst`、`gpt-6.2-sol` 和 Generations 端点做单张验收：能解析出 SVG，两份用量能追踪，账单金额符合预期，再放开批量。应用遇到 400 时应把具体字段报给调用方；遇到 TLS EOF 则按传输故障处理，避免把偶发断连记成模型能力不足。

如果任务只是生成简易几何图，文本模型写 SVG 通常就够用；如果业务依赖 Image Edits 修改旧图，或当前 Responses 工具只接受 `png` 和 `jpeg`，就沿用端点允许的栅格输出。只有交付环节确实需要可编辑路径时，再决定是否引入本地矢量化。
