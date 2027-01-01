> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 用 Chrome DevTools MCP 接管本地联调

> **摘要**：让 Coding Agent 接入已经登录的 Chrome，前端排错就能从截图猜测转向浏览器证据。本文给出三端启动命令、9222 端口验收方法，以及 MCP 和 Token173 的配置示例，并用异常堆栈、支付错误、样式覆盖、首屏性能四个案例说明怎样验证修改。

> **标签**：Chrome DevTools / MCP / Coding Agent / 前端调试 / Web 性能

---

Agent 刚改完导航栏组件，构建通过，浏览器里的按钮却还是灰色。这时再让它读一遍源码，未必能查出问题：最终颜色取决于浏览器跑完层叠和继承之后的结果。截图只能确认按钮确实是灰的；要知道是哪条规则获胜、变量在哪一级断掉，得去看当前页面的计算样式。

Chrome DevTools MCP 让 Coding Agent 可以自己取这些证据。下面用一个监听 `127.0.0.1:9222` 的专用 Chrome 实例搭建联调环境：先确认连接指向正确的浏览器，再验证 Agent 能否在同一个标签页里复现问题、修改源码并复测。

## 接入之前，先分清哪两条链路？

一条链路通往浏览器，另一条通往模型。Claude Code、Cursor 或 Pi Agent 能否使用某份配置，取决于该客户端的配置格式和模型接入方式；即使两条链路都由同一个 Agent 发起，连接失败时也应分开排查。

[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) 是 Chrome 团队开源的 Node.js 服务，采用 Apache-2.0 许可证。这里以 `v1.14.0` 为功能讨论的版本参照。客户端用 Model Context Protocol（MCP）发出工具调用，服务端把操作交给 Chrome DevTools Protocol（CDP）。`--browserUrl` 提供用于发现调试目标的 HTTP 地址，后续的 CDP 会话通过 WebSocket 建立。

```mermaid
flowchart LR
    A[IDE 或终端里的 Coding Agent] -->|MCP / JSON-RPC| B[Chrome DevTools MCP]
    B -->|CDP / WebSocket| C[专用 Chrome 实例]
    A -->|模型 API 请求| D[Token173]
```

复用进程的价值在于保留现场：测试账号已经登录，Vite 页面已经打开，复现问题所需的操作也可能已做了一半。MCP 可以继续观察这个标签页，不必再开一个空白浏览器重做准备。改完组件后，可以先看 HMR 是否已更新页面；确实需要重载时再刷新，避免把只存在于当前页面内存里的复现条件清掉。

## 如何启动 Chrome，并证明 9222 连的是对的实例？

用独立的 `--user-data-dir` 启动一套调试浏览器。第一次打开时，用测试账号登录；下次启动同一份开发配置目录，就可以在会话尚未过期时继续使用。日常浏览器的 Cookie 和标签页不需要带进来。下面三组命令分别对应各平台，执行其中一组即可。

**Windows · PowerShell**

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --remote-debugging-port=9222 `
  --user-data-dir="$env:LOCALAPPDATA\Google\Chrome-Dev-Profile"
```

**macOS · Terminal**

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/Library/Application Support/Google/Chrome-Dev-Profile"
```

**Linux · Bash**

```bash
google-chrome \
  --remote-debugging-port=9222 \
  --user-data-dir="$HOME/.config/google-chrome-dev-profile"
```

Chrome 可能输出下面这样的监听提示；是否能在当前终端看到它取决于启动方式。

```text
DevTools listening on ws://127.0.0.1:9222/devtools/browser/...
```

更直接的检查是访问 `http://127.0.0.1:9222/json/version`。它应该返回 JSON，其中能找到浏览器版本、协议版本和浏览器级 WebSocket 地址。以下字段值仅用于说明返回格式，以本机输出为准。

```json
{
  "Browser": "Chrome/131.0.6778.86",
  "Protocol-Version": "1.3",
  "User-Agent": "Mozilla/5.0 ...",
  "V8-Version": "13.1.201.8",
  "webSocketDebuggerUrl": "ws://127.0.0.1:9222/devtools/browser/..."
}
```

如果读取失败，先看调试窗口是否还在、9222 是否被别的进程占用，以及启动命令是否使用了专用数据目录。能读到版本也只证明浏览器发现端点可达。登记 MCP 之后还要列出页面，核对项目的 URL 或标题，才能证明 Agent 连到了预期的标签页。

## Agent 怎样登记工具，又怎样选模型？

对采用 `mcpServers` 配置结构的客户端，把下面这段合并进它的 MCP 设置。运行 MCP 的环境需要能执行 `npx`，并能访问前面验收过的本地地址。

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--browserUrl",
        "http://127.0.0.1:9222",
        "--no-usage-statistics"
      ]
    }
  }
}
```

`--browserUrl` 让 MCP 服务连接已经启动的 Chrome；`--no-usage-statistics` 关闭该服务的使用统计。示例保留 `@latest`，它会随包发布而变化；团队如果需要重现同一套工具行为，应记录验证过的包版本，并以客户端实际列出的工具名和参数为准。

模型侧可以使用 OpenAI 兼容入口 `https://token173.net/v1`。如果所用 Agent 支持从以下环境变量读取设置，可在启动 Agent 的同一个 shell 里执行：

```bash
# 配置模型请求的入口和凭证
export OPENAI_BASE_URL="https://token173.net/v1"
export OPENAI_API_KEY="sk-替换为你的密钥"

# 选择客户端要请求的模型
export AGENT_MODEL="claude-5-5-sonnet"
```

`AGENT_MODEL` 是这里的配置示例，并非通用变量名；网关是否提供 `claude-5-5-sonnet`、客户端是否能通过所选接口调用它，都应单独确认。若客户端有自己的提供方设置，在那里填写对应项。验收时先单独发一条轻量模型请求，再让 Agent 列出 Chrome 页面：前者失败查模型名、凭证和接口，后者失败查 MCP 进程、端口和运行环境。关掉 MCP 的使用统计，并不会阻止客户端把工具结果放进发往模型的上下文。

## 首屏慢，怎样让 Agent 拿到可以复查的证据？

从一次边界清楚的性能录制开始。可以这样交代：对当前开发页录一段包含重载的性能追踪，指出最大内容绘制（LCP）候选元素，并在时间线上标出可能推迟它的资源或主线程任务。先确认选中了目标页面，再调用当前版本暴露的性能录制或分析工具。

如果候选元素是一张首屏背景图，应分清图片何时被发现、何时请求、何时渲染。若瓶颈在可直接设置优先级的首屏图片请求，可以评估 `fetchpriority="high"`；若资源早已下载完而绘制仍延迟，应查看脚本执行和主线程占用，判断拆分 bundle 是否对症。第三方脚本出现在火焰图里，也不等于它阻塞了 LCP，先核对时间关系。修改后的对比应尽量使用相同的缓存设置和页面入口，报告里保留哪段时间发生了变化。

## 压缩后的异常，怎样落到本地源码？

先让 Agent 重做触发异常的最小操作，列出近期控制台消息，再用 `get_console_message` 查看目标消息详情。提示词可以要求它给出异常文本、最接近业务代码的栈帧和修改建议，并在读到源码前不要动文件。

例如页面抛出 `TypeError: Cannot read properties of undefined (reading 'token')`。如果堆栈已有可用的 Source Map 映射，可能会指到 `webpack:///src/api/auth.ts:42:15`；这时再打开工作区的 `src/api/auth.ts`，确认映射和本地构建是否对应，顺着调用链追踪那个 `undefined` 来自哪里。修复既可能是处理可预期的空值，也可能是纠正上游返回契约。证据不足时保留压缩栈位置，不要把猜出的源码行号当作定位结果。给出 Diff 后，用相同操作复测控制台和用户可见行为。

## 支付失败提示，断网和 HTTP 500 能用同一个用例测吗？

应拆成两个用例。请求被中止时通常走网络错误分支；服务端返回 HTTP 500 时，客户端拿到了响应，代码可能走另一条处理路径。以 `/api/v1/payment/checkout` 为例，可以让 Agent 分别验证两类失败是否出现预期的 Toast，并在报告里写明实际触发的是哪一种。

在 `v1.14.0` 的网络模拟场景中，`abort` 可用于验证请求中断，`allow-origin` 涉及跨域响应行为；这两个选项本身都不等于返回 500。要测指定状态码，先检查工具是否支持构造响应；若不支持，用现成的测试后端或本地 Mock 路由提供 500，再让 Agent 在测试页面触发结账按钮。

验收时先查看对应网络记录，核对是失败的请求还是确实收到 500，再用 `take_screenshot` 确认“支付失败，请重试”是否出现在预期位置。Toast 停留时间较短时，可同时检查页面快照中的提示文本。结束后清理临时规则，免得下一个开发用例继承这次的网络条件。

## 按钮颜色不对，先改 CSS 还是先看计算值？

先取计算值。让 Agent 在目标标签页定位导航栏按钮，查看最终 `color`、命中的声明，以及 `--primary-color` 的继承路径。所装版本如果提供样式检查工具，直接用它读取；否则可用 DevTools 的 Computed 面板交叉确认。

一个典型现场是：声明里出现 `color: var(--primary-color)`，但上层容器的 class 拼错，负责设置变量的选择器根本没有命中。若 `var()` 没有提供 fallback，变量缺失可使该声明在计算时失效，`color` 可能继承上级颜色，于是按钮看起来是灰色。也要区分变量存在、却被另一条规则覆盖的情况。找到原因后，再改对应的 `.vue` 或 `.tsx` 文件，等 HMR 生效并复查计算值。要验收的是规则和颜色都正确，避免新增一条高优先级规则把问题盖住。

## 已有 Playwright，还需要接入 DevTools MCP 吗？

取决于这次是定位未知问题，还是重复验证已知行为。脚本可以做自动等待、重试和会话保存，也可以采集 Trace；当待测行为已经说清楚，把它写成确定性断言通常更容易纳入 CI。MCP 的长处在于排查路径还没确定时，Agent 能根据症状决定下一步看网络、样式还是控制台。

| 评估项 | 截图驱动的视觉 Agent | Playwright / Puppeteer 脚本 | 连接本地 Chrome 的 DevTools MCP |
|---|---|---|---|
| 可用证据 | 像素适合确认布局、遮挡和提示位置 | 可以按脚本读取 DOM、响应及追踪记录 | 可以围绕同一个现场切换日志、样式、网络和性能证据 |
| 模型输入开销 | 频繁上传整屏图像会抬高开销 | 测试执行本身可以完全不调用模型 | 精简后的文本开销较可控；长响应体和 Trace 仍需筛选 |
| 登录会话 | 是否持久化取决于浏览器环境 | 可通过持久化上下文或 `storageState` 等方式管理 | 可沿用专用开发窗口里的测试账号状态 |
| 异常后的下一步 | 依赖画面推断，容易被布局变化干扰 | 可按预先写好的等待、重试和断言继续 | Agent 能根据工具结果调整检查方向，结论仍需复测 |
| 等待时间 | 受截屏传输与图像推理影响 | 取决于浏览器启动和测试步骤 | 省去新建 Chrome 进程的时间，仍需等工具和模型返回 |

具体到收银台，MCP 适合找出为什么某类失败没有提示；查清之后，可以把 500 响应和 Toast 文案做成脚本断言。截图则留给必须肉眼确认的布局结果。

## 多标签页、WSL2 和长追踪，分别会卡在哪里？

- **连上了却查错项目：** 先用 `list_pages` 核对页面 URL，例如 `localhost:3000`，再用工具返回的页面标识选中目标。两个项目可能共用相似标题，别只说“当前页面”。
- **Windows 能访问端口，WSL2 里却不通：** 两边的 `127.0.0.1` 是否互通取决于实际网络配置。先在运行 MCP 的环境里验证 `/json/version`；不通时，优先把 MCP 和 Chrome 放到同一侧运行，或使用已验证的本机环回互通方式。CDP 可以读取页面数据、执行 JavaScript，调试端点应留在本机，不要为省事把 9222 暴露到所有网络接口。
- **开着 F12 时录制结果不一致：** CDP 并非只能有一个客户端，但多个调试会话可能同时刷新页面、拦截请求或尝试录制，导致本轮结果难以解释。出现干扰时暂停其他调试操作，再单独复测。
- **录得越久，处理越慢：** 多标签页和大型 Trace 会增加资源占用。先缩短录制区间，只发与问题有关的摘要；调试实例持续占用过高时，结束录制、关闭闲置页，必要时重启专用进程。若确认模型 HTTP 请求超过客户端的 30 秒限制，再按需尝试 60 秒或更长的超时，并在客户端支持时开启流式输出。流式输出有助于接收增量结果，但不会缩小请求体。

这套环境可以用一次很小的修复验收：让 Agent 选定标签页，记录一个可复现的异常，给出最小 Diff，再在相同条件下复测。只要结果能回溯到一条控制台消息、一份计算样式或一段时间线，后续就能把排查经验写进可重复的回归用例。
