> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness桌面实战：装插件、接模型

> **摘要**：插件装完却找不到，模型接通了却发不了图，这两类问题往往要从不同的配置入口查起。本文从桌面版与 Web 版的 Profile 隔离讲起，给出图形界面、命令行和补丁三套装载流程，再演示如何直连官方模型、配置兼容 API，并处理 MCP 权限、配置覆盖和升级后的故障。

> **标签**：DeepSeek / Harness / MCP / Agent 工程 / 模型 API

---

在终端看到插件安装成功，回到 DeepSeek Harness 桌面端却找不到它。这时候继续重装，往往只会把同一条命令再跑一遍。先问一句：终端把插件装进了哪个 Profile？模型接入也有类似的错位：提供商能列出模型，不代表当前会话已经切过去；文本能发，也不代表客户端知道这个模型能收图。把安装位置、加载时机和会话状态分开看，排障会快很多。

### 先把运行位置标在地图上

DeepSeek AI 开源的 DeepSeek Harness，命令名是 `dsh`。它用 Cordis 组织扩展：模型适配、MCP 客户端、图像解析和工具调用都可以落在插件上。桌面应用则在本地 Web UI 外套了一层原生窗口，安装包还带着自己的运行时。看上去是相似的界面，背后却有两套配置环境。

| 要看的地方 | 桌面应用 | 用 `npx @deepseek-ai/dsh web` 启动的 Web 环境 |
| --- | --- | --- |
| Profile 目录 | `$DSH_HOME/profiles/desktop` | `$DSH_HOME/profiles/web` |
| Node.js 从哪来 | 安装包自带 Node.js 和 `pnpm` | 依赖系统的 Node.js `^22.19.0` |
| 插件写到哪里 | 管理时显式指定 `--profile desktop` | 要明确指向 Web 配置，可指定 `--profile web` |
| 本地安装结果 | 桌面端独立维护 | 不与桌面端同步 |

每套 Profile 都有自己的初始 Bundle。随后依次应用该 Profile 下的 `cordis.patch.yml`、`$DSH_HOME/cordis.patch.yml`，最后才轮到启动命令传入的 `--patch`。排查某个值为何没有按预期改变时，按这个顺序往后找，看看是不是有更晚加载的配置覆盖了它。尤其是全局补丁，它和某一套 Profile 下的补丁作用范围不同。

刚装好桌面端，先从应用图标打开一次，等它生成 `profiles/desktop`，再用终端或编辑器接手。项目目前仍是 developer preview，遇到字段或菜单与示例不一致，先核对正在运行的版本及对应文档。

### 从插件的来源决定怎么装

#### 手上只有 npm 包名：先走应用菜单

日常试用从左下角的 **Settings → Plugins** 进。可以浏览列表，也可以搜索完整包名，比如 `@dsh-external/dsh-vision-toolkit` 或 `dsh-tabbit`。点 **Install** 后，后台会用桌面端自带的 `pnpm` 拉取依赖，等安装队列跑完，再按界面提示操作。

这里有个容易忽略的停顿：安装完并不总等于当前宿主已经载入它。涉及宿主逻辑的扩展，需要退出并重新打开应用，让 Host 进程重建 Cordis 插件树。浏览器式的刷新只能更新页面，看见界面重新绘制也不能说明 Host 已经重启。

桌面端还有实验性的 Creator Mode。会话中可以用自然语言描述想要的能力，由 Agent 生成并挂载插件。产物会留在当前 Profile 里，下次启动仍可能加载；如果只是试验，结束后记得回到插件列表核对留下了什么。

#### 想固定版本或纳入脚本：用桌面端的命令

推荐列表之外的包、指定版本的依赖和批量维护，都更适合从终端处理。先在应用顶部菜单打开 **Manage dsh Command… → Install**；中文界面对应“管理 dsh 命令… → 安装”。桌面端会把自带的命令注册到用户的 `PATH`，macOS 默认在 `/usr/local/bin/dsh` 建立符号链接。打开一个新终端，检查命令是否可用：

```bash
dsh --version
```

接下来彻底退出桌面应用再修改 Profile。Windows 下关掉主窗口可能只会把程序留在托盘，要从托盘菜单执行退出。宿主在运行时会锁定 Profile 状态，此时从另一个进程动配置，容易出现写入冲突或状态被覆盖。

```bash
# 将视觉工具安装到桌面端使用的配置环境
dsh plugin --profile desktop add @dsh-external/dsh-vision-toolkit

# 从解析后的配置中找出该插件
dsh --profile desktop --dump-config | grep vision-toolkit
```

需要维护时，`update` 和 `remove` 分别负责更新与移除。下面两条按需运行；这里用刚装的包举例，维护别的插件时换掉变量值。

```bash
vision_plugin='@dsh-external/dsh-vision-toolkit'

# 需要更新时运行
dsh plugin --profile desktop update "$vision_plugin"

# 需要卸载时运行
dsh plugin --profile desktop remove "$vision_plugin"
```

安装或更新后，把桌面端重新打开，到 **Settings → Plugins** 核对插件和可用的配置入口。终端输出能告诉你写入了哪套配置，界面则能帮助确认桌面进程重启后看到了什么。

#### 代码还在本地改：直接挂到 Cordis

自己写的 TypeScript 或 JavaScript 扩展，可以通过 `apply(ctx)` 暴露插件入口，用 `ctx.tools.register` 登记工具。把能被运行时加载的入口文件准备好，再用绝对路径指向它。长期使用时，把下面的插入项放进 `$DSH_HOME/profiles/desktop/cordis.patch.yml`，并换成本机真实路径：

```yaml
- insert:
    - id: custom-greet-tool
      name: '/Absolute/Path/To/my-plugin/index.js'
```

如果只想跑一轮调试，可以在源码或 CLI 环境中用启动参数带一份临时补丁。下面启动的是 Web 调试进程，这份配置只对该次启动生效：

```bash
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

### 外部工具接进来之前，单独试一遍 MCP

MCP 接入最费时间的情况，是服务进程、传输和宿主配置同时出问题。可以先在 Harness 外验证服务能不能完成 JSON-RPC 2.0 的 `initialize`。走 `stdio` 时，子进程的 `stdout` 留给协议消息，调试输出走 `stderr`；启动时随手打到标准输出的一行日志，也可能让宿主无法解析消息。远端服务如果使用 `HTTP + SSE`，则要确认服务和客户端插件支持相同的传输方式。握手通过后，再验证 `tools/list` 能枚举工具以及 `tools/call` 能否正常调用。

以本地文档检索服务为例，下面是传给 MCP 客户端插件的配置示意。`command` 和 `args` 决定怎样启动子进程，`DOCS_ROOT` 由这个示例服务读取；实际文件路径和字段位置按本机环境与插件版本调整。

```json
{
  "mcpServers": {
    "internal_docs": {
      "command": "node",
      "args": ["/absolute/path/to/docs-mcp-server.mjs"],
      "env": {
        "DOCS_ROOT": "/absolute/path/to/approved-docs"
      }
    }
  }
}
```

检索范围明确的只读工具可以考虑自动放行。涉及改文件、删数据、执行 Shell，或者会改变外部系统状态的请求，留给人确认。`DOCS_ROOT` 只是交给子进程的一项配置，服务是否遵守取决于它自身的实现。

### 给推理循环接上模型

Harness 负责维持上下文、推进推理循环、调度工具并把执行结果送回模型。模型算力还得来自自己配置的服务。跑 Agent 和发一条聊天消息的账单也可能很不一样：工具一轮轮返回内容，后续请求还要带上相关上下文，Token 容易在循环里累积。选模型时，把日常高频任务和确实需要深度推理的任务分开考虑。

桌面端将凭证和普通模型配置分开。通过界面填入的 Key 是只写的，保存后不能从输入框读回；本地明文凭证位于 `$DSH_HOME/.credentials.yaml`。普通配置保留的是脱敏描述或 `apiKeyEnv` 这样的环境变量引用。因此，备份补丁和备份凭证应当分开处理，也别把凭证文件提交进仓库。修改模型设置后，新请求即可使用更新后的配置，不必为了这次修改重启应用。

#### 官方服务能直达，就从内置提供商入手

在 **Settings → Models** 找到 **DeepSeek**，把从 `platform.deepseek.com` 生成的 API Key 填进去并保存。模型选择器会同步官方列表，可按任务挑选：例如把 `DeepSeek-V4-Flash` 用于高频 Agent 循环，把 `DeepSeek-V4-Pro` 留给更复杂的推理。需要控制思考深度时，再按模型支持情况调整 `reasoningEffort`，可用档位为 `off`、`low`、`high`、`max`。

同一页也有 Anthropic、OpenAI、Moonshot AI 和智谱等内置入口。使用哪家，就给对应卡片填哪家的官方凭证。先发一个简短的文本请求，确认选定的提供商和模型能一起工作，再放进项目任务里。

#### 想在同一入口换模型，就配置兼容端点

项目里经常要换挡：检索或生成脚手架交给 `DeepSeek-V4-Flash`，遇到复杂重构、图像理解再切到 Claude 或 GPT 系列。多家官方服务分别接入时，网络可达性、支付方式和额度都得单独维护。也可以通过 `@deepseek-ai/dsh-llm-pi-ai` 添加兼容端点，例如用 Token173 的 Base URL 和令牌统一配置。哪些模型能调、延迟如何、费用怎么算，应以账号实际可用的列表、服务条款和测试结果为准。

打开 **Settings → Models → + Add model provider**，点到 **Custom model API** 后逐项填写：

| 字段 | 示例与填写依据 |
| --- | --- |
| **Provider ID** | `token173`。它会被凭证、默认模型与历史会话引用，建好后尽量保持不变。 |
| **API Format** | 按端点支持的协议选 `OpenAI Chat Completions` 或 `Anthropic Messages`。前者的配置值为 `openai-completions`。 |
| **Base URL** | `https://token173.net/v1` |
| **API Key** | Token173 控制台生成的令牌。 |

填好后点击 **Fetch available models**，客户端会请求 `/models`。勾选模型时可以带入列表提供的上下文窗口和最大输出参数；如果列表没有返回所需条目，也可以手填端点支持的模型 ID。名称相似的模型未必接受相同的输入，模型能否看图要单独确认。

自定义模型最初只启用文本。对本身具备视觉能力的模型，打开 **Model options → Input types**，勾上 **Image** 并保存。回到主界面，先通过 **Select Workspace** 指定项目目录，再从选择器切换到新配置的模型。试跑时先发文本，再用一张不含敏感信息的测试图验证图像输入。

#### 同一份配置也可以用 YAML 管

在设置页点 **Open configuration file**，或者直接打开桌面 Profile 下的 `cordis.patch.yml`。下面声明两个模型及各自的输入类型，并用 `apiKeyEnv` 指向环境变量，避免把令牌写进补丁正文。

```yaml
- id: llm-pi-ai
  name: '@deepseek-ai/dsh-llm-pi-ai'
  config:
    providers:
      token173:
        api: openai-completions
        apiKeyEnv: TOKEN173_API_KEY
        baseURL: https://token173.net/v1
        models:
          - id: claude-sonnet-5-5
            input: [text, image]
          - id: deepseek-v4-flash
            input: [text]
        compat:
          maxTokensField: max_tokens
```

变量需要出现在实际启动 Harness 的进程环境里。只在另一个终端设置 `TOKEN173_API_KEY`，已经从桌面图标打开的应用不会读到它。如果编辑的是现有提供商，先保留一份完整配置块，再在副本上修改。Cordis 补丁应用到同名配置行时会把整行换掉，内部字段不会逐个递归合并。只贴一段新字段，可能连原先还要用的设置也一起丢掉。

### 按症状找故障落在哪一层

| 看到的现象 | 从哪里下手 |
| --- | --- |
| CLI 提示 Profile 未初始化 | 打开桌面应用让它建好 `profiles/desktop`，彻底退出后再执行命令。 |
| 安装命令成功，桌面插件列表没变 | 核对 `--profile desktop` 是否漏写；再检查当时有没有未退出的托盘进程。 |
| 装完社区扩展后应用启动即崩溃 | 在原生恢复窗口（Recovery Dialog）选择禁用第三方扩展后重新启动，再处理桌面补丁里冲突的 `insert` 项。 |
| 应用升级后终端提示 CLI 版本不匹配 | 在顶部菜单选 **Manage dsh Command… → Repair**，修复命令链接。 |
| 能收发文字，附件图片却选不了或被拒绝 | 检查当前模型是否真的支持视觉，再检查 **Input types** 里的 **Image** 或 YAML 中的 `input: [text, image]`。 |
| 改好默认模型后，老会话仍在使用旧模型 | 给新任务另开会话。已有会话保留创建时的模型，以便回放执行轨迹；默认设置只影响新建会话。 |

### 让测试环境和日常工作隔开

Cordis 插件会进入 Harness 的宿主进程，以当前系统用户的权限运行，没有单独的进程沙箱替你挡住文件读取或环境变量访问。试新包时，先开一个内容有限的 Workspace，别直接挑主目录或存放生产密钥的仓库。小工作区能减少误操作，但不会收回插件已有的系统权限。

- **装前看挂载点。** 检查社区插件是否使用 `tools/pre-execute`、`agent/pre-step` 等拦截点，留意它读了哪些数据、会向哪里发请求。
- **升级前留下可复现的配置。** 记录当前桌面端版本，备份 `$DSH_HOME/profiles/desktop/cordis.patch.yml`，升级后先用测试工作区确认插件和模型仍能工作。
- **移除时核对残留。** 卸载命令处理的是插件代码与挂载配置。插件生成的数据库或缓存，例如 `$DSH_HOME/memory/` 下的相关数据，要按实际用途另行处理。卸载桌面应用之前，也可以先从菜单撤掉 `dsh` 的注册。

下一次要把一个新工具交给 Agent，我会先把验收拆成三步：确认扩展进入了桌面 Profile，确认模型能处理任务需要的输入，再在小工作区试一次带工具的请求。这样即使失败，也能知道该查启动日志、模型参数，还是工具权限。插件字段与传输支持可对照 DeepSeek Harness 仓库和 Model Context Protocol 规范，模型的可用范围与计费则以所选服务的最新说明为准。
