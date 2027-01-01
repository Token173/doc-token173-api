> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness 速查：桌面、手机与 API

> **摘要**：按实际工作流梳理 DeepSeek Harness 的部署与接入：先选浏览器、桌面客户端或手机，再确定 Agent 运行在哪台设备、模型请求发往哪里。附启动与插件命令、API 配置项、移动端远程功能限制，以及对外开放服务前的权限检查。

> **标签**：DeepSeek Harness / 人工智能 / 安全 / AI Agent / 模型 API

---

部署 DeepSeek Harness 时，先定三件事：**Agent 在哪里执行、你从哪里操作、推理请求发给谁**。电脑上装了图形客户端，文件和工具通常由电脑上的运行时处理；手机通过 SSH 接入时，手机可以负责交互，工作区仍留在远端主机。无论从哪块屏幕发起任务，模型能看到哪些上下文，最终都取决于运行时发出的请求。把这三条线分清，再选客户端和 API，会少走不少弯路。

## 按执行位置选入口

| 入口 | 运行要求与系统 | 优先考虑的场景 |
|---|---|---|
| 官方 `dsh web` | macOS、Windows、Linux 均可部署，也可经 SSH 登录主机后操作。需要准备 Node.js；从仓库构建可用 `pnpm` | 想尽快用到上游功能，或把 Agent 常驻在没有桌面的 Linux 主机上 |
| DSH Desktop | Windows x64、macOS Universal、Linux x64/arm64；随应用打包 Electron、Node.js 和 DSH | 需要托盘常驻、从工程目录启动，或并行维护多套插件配置 |
| DSH Go | Android 8.0+ 有项目发布的 APK；iOS 需自行构建和签名。可以使用手机内的免 Root Linux 环境，也能接入 SSH 主机 | 手机上处理轻量任务，或外出时查看、审批电脑端的工作 |

三个入口共享同一套上游设计。DeepSeek AI 于 **2027 年 1 月**开源 `deepseek-ai/deepseek-harness`，内核基于 Cordis 的微内核思路：引擎安排推理、工具调用及上下文传递，模型适配、交互界面和会话持久化则通过插件接入。DSH Desktop 和 DSH Go 均由独立社区维护；使用同一内核不代表它们是 DeepSeek AI 发行或背书的客户端。

以下为 **2027 年 1 月**的项目快照，版本和仓库热度会随发布变化：

| 仓库 | 对应版本 | 许可证 | GitHub 数据 |
|---|---|---|---|
| `deepseek-ai/deepseek-harness` | `dsh-v0.2.3-alpha.4` | MIT | 291,607 Star；36,610 Fork |
| `anywhere-labs/dsh-desktop` | `v2.0.24-beta.4` | MIT | 37,367 Star |
| `ccch1mneyyy/dsh-Go` | `v1.7.0` | AGPL-3.0 | 39,663 Star |

DSH Go 还曾在 **2027 年 1 月 30 日**位列 Trendshift 全语言日榜第一。选型时更有用的是上面的平台和运行条件：服务常驻看 Web，桌面工程看 Desktop，手机上需要实际执行或接管才看 Go。

## 第一次启动：先让界面连上运行时

**浏览器入口。** 在已就绪的 Node.js 环境中执行下面的命令，启动后在运行主机上打开 `http://127.0.0.1:3080`。如果命令是在 SSH 会话里执行的，`127.0.0.1` 指远端机器；电脑浏览器里的同名地址不会自动指向服务器。

```bash
npx @deepseek-ai/dsh web
```

**桌面入口。** 从 DSH Desktop 的 Release 选包：Windows 用 NSIS 安装包，macOS 用 Universal DMG。关闭主窗口通常只会把界面收进系统托盘，后台 Host 仍继续运行。Linux 有 `.deb`、`.AppImage`、`.tar.gz` 可选；Ubuntu 24.04 及更新版本可优先装 `.deb`，由安装包处理 Chromium 沙箱需要的 AppArmor 配置。下载后可以用 `SHA256SUMS.txt` 对照安装文件的摘要。

已有项目时，直接把工程目录交给启动命令。应用把专用的 `dsh`、`pnpm`、`node` 命令垫片放在私有 `user-data` 目录里，无须改动系统全局 `PATH`。

```bash
# 把路径换成实际存在的工程目录
dsh-desktop /path/to/your-workspace
# 安装的是 Beta 版时，改用这一行
# dsh-desktop-beta /path/to/your-workspace
```

**手机入口。** 适配的 Android 机型可直接使用项目发布的 APK，常见的 ARM 设备可选择 `arm64` 包。按上述时间快照，iPhone 仍走开发与真机测试流程：在 macOS 上按仓库的 `app/ios/README.md` 构建并签名，不能照搬 Android 的安装步骤。

## 模型能否调用：核对地址、令牌和模型名

Web、Desktop 和 Go 使用的都是运行时里的模型适配层。设置前先看清当前会话连接的是本机实例还是远端实例，再打开 **Settings → Models**。手机接管电脑时，应在承载该会话的实例中核对模型配置，以免在另一套环境里保存了参数。

| 配置项 | 厂商直连 | 通过 Token173 接入 |
|---|---|---|
| 适配器 | 优先选对应厂商的预设；端点兼容时可用 `OpenAI Compatible` | 进入 **Settings → Models → Custom**，选择 `OpenAI Compatible` |
| API Base URL | 使用厂商公布的地址，如 DeepSeek 的 `https://api.deepseek.com/v1` | 填 `https://token173.net/v1` |
| API Key | 从 DeepSeek、OpenAI 或 Anthropic 等服务商控制台获取与端点匹配的凭证 | 使用 Token173 控制台发放的令牌 |
| Model ID | 按厂商标识填写，例如 `deepseek-chat` 或 `deepseek-reasoner` | 按平台列出的调用名称逐项添加，不要用产品展示名猜接口标识 |

**如何选。** 当运行主机能稳定访问厂商接口，希望由模型厂商直接管理凭证和账单时，优先直连。若桌面和移动工作流经常切换多个模型，也可评估用一个 OpenAI 兼容入口统一管理连接。国内访问延迟、按量结算条款与私有化部署条件，分别以实际网络测试及服务约定为准。使用托管入口后，该入口也参与处理模型请求，选择时应一起考虑上下文的数据范围。

**如何验收。** 保存到实际使用的 Profile，先发送一条不含敏感信息的测试消息。若请求失败，先从运行主机检查地址是否可达，再确认密钥归属和 Model ID 是否匹配。模型配置成功后，使用该配置的 Agent 插件可以共享同一个推理入口，无须为每个插件改源码。

## 桌面配置：插件找不到，先看 Profile；状态丢了，再看端口

DSH Desktop 默认有 `desktop` 和 `web` 两套 Profile，各自保存插件 bundle、依赖与 patch。切到另一套配置后，之前安装的插件不会自动出现。日常使用可从托盘菜单打开 **Open DSH Terminal**，让终端直接对应当前激活的 Profile；若使用系统终端，建议明确写出目标 Profile。

```bash
# 将 example-plugin 替换成已审核的真实插件名
plugin_name='example-plugin'

# 在托盘打开的 DSH 终端中，按需执行相应操作
dsh plugin add "$plugin_name"
dsh plugin update
dsh plugin remove "$plugin_name"

# 从系统终端向 desktop Profile 添加插件
dsh plugin --profile desktop add "$plugin_name"
```

这几条是独立操作；添加、更新或卸载后要重启应用，才会按新配置加载。可以留一套 Profile 专门验证插件组合，但 **Profile 主要分开配置和依赖**。若要限制代码能读取哪些宿主文件或环境变量，还得依靠系统权限或单独的运行环境。

另一个容易忽视的设置是 `dsh-desktop.port: 0`。值为 `0` 时，程序选择可用的回环端口，能减少与其他服务的冲突。不过，浏览器按来源区分 `localStorage`，端口改变也会改变来源。如果某个界面插件在重启后像是忘记了上次的状态，检查是否用到了本地存储，再考虑固定端口，例如 `43189`。

## 移动端：本地执行与接管主机分别适合什么

**需要操作手机工作区时，选本机。** Android 版自带免 Root 的 Ubuntu、Node.js 和 DSH；iOS 测试版可使用可选的 Alpine 环境。在这种模式下，插件在手机上运行，可以读写本地工作区，也可呈现兼容的原生插件卡片。会话历史与工作区默认由手机上的环境保管；用户发起推理后，请求所需的上下文仍会交给所选的官方 API 或托管服务。若插件主动联网，还要另行核对它会发送什么，不能从“本机模式”推断所有数据都不会离开设备。

**已有电脑工作区时，选远程。** 在主机装好 `@deepseek-ai/dsh` 后，DSH Go 可通过密码或私钥建立 SSH 连接。主机还没启服务，可让应用托管启动 `dsh web`；已有运行实例，就选择连接现有服务。需要跨网络继续桌面会话时，也可评估 DSHarness Remote 通道。

**功能按连接模式验收。** 移动端提供 Steer，可在生成过程中插入补充要求，也可管理排队消息；支持在原生卡片和官方 Web 界面之间切换，并能生成端到端加密的对话回放链接。经用户授权后可以辅助操作手机屏幕，敏感操作默认按三档设置人工确认。不过，项目文档 `03-engine-hosts.md` 对 DSHarness Remote 模式列出的支持范围仅有图片附件和基础插件开关；通过这条通道连接时，暂不能在 App 中打开完整 Web 版，也不能导出全量会话日志。若任务依赖后两项，选入口时就要把限制算进去。

## 开放给其他设备之前，检查四道边界

上游仓库的 `SAFETY.md`（2027 年 1 月）将该阶段定位为开发者预览，尚未完成全面安全审计。内置沙箱、Approval 和提示约束能参与风险控制，但不能替代宿主权限与网络访问控制。部署时可逐项检查：

1. **运行账号能读到什么。** 对需要执行工具的实例，优先选择 Docker、专用虚拟机或受限系统账号，只把任务需要的目录交给进程。生产密钥、核心凭证和私人文件不要随宿主目录一起暴露给 Agent。
2. **插件安装会执行什么。** `dsh plugin add` 可从 npm 或 Git 仓库取回代码，安装过程中可能执行构建脚本。接入社区插件前，检查依赖与脚本；从 Git 引入时固定 commit 哈希。先在不带敏感凭证的环境验证，再装入日用 Profile。
3. **谁能连到服务。** `dsh-desktop` 与 `dsh --profile web` 默认监听 `127.0.0.1`。确需跨设备发布时，把 HTTPS 和访问控制放在反向代理上，避免直接映射后端端口；代理需正确传递 `Host`，并支持 WebSocket 的 `Upgrade`。应用侧配置实际发布地址及允许的主机名：

```bash
# 域名和路径要与反向代理上的公开入口一致
dsh --profile web --public-url https://app.example/ui/ --trusted-host app.example
```

域名检查与用户身份认证是两回事。受信任的 `Host` 可以约束应用接受的主机名，不能据此识别访问者；对外开放时仍需单独控制谁有权登录。

4. **移动操作可以做到哪一步。** SSH 优先使用带口令的私钥，并限制远端账号可操作的工作目录。启用屏幕辅助时，保持高风险动作的人工确认；支付和即时通讯等涉及资金或对外发送的操作，不要全自动放行。

部署完成后，用一条任务做交接验证：从准备长期使用的入口发起请求，让 Agent 在指定工作区完成一次简单操作，再确认插件属于正确的 Profile、模型调用经过预定接口。手机接入时，再单独核对任务实际跑在哪台设备、远程模式能否打开所需界面。这样以后更换客户端、迁移主机或调整模型时，可以分别定位界面、执行权限和 API 配置，有问题也不必把整套环境重装一遍。
