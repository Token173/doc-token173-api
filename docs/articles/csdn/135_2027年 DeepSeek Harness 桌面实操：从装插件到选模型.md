> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness 桌面实操：从装插件到选模型

> **摘要**：终端显示插件已安装，桌面端却看不到？问题往往出在配置目录和应用进程。这篇教程用一次最小验证串起图形界面、命令行和本地源码三种加载方式，再说明如何试用社区模型、配置官方密钥，以及通过 Token173 接入自定义模型。

> **标签**：DeepSeek / Harness / Cordis / 插件开发 / 大模型API

---

终端说插件装好了，为什么 DeepSeek Harness 桌面版的设置页里一个入口都没多？如果你刚用 Web 版跑过同一个插件，很容易怀疑下载失败，其实更值得查的是：刚才那条命令改的是哪个 profile？

把桌面工作台跑通，可以分成两个可单独验证的动作：先确认扩展已经进了桌面端的运行环境，再确认新会话能调用你选的模型。两者并不总要一起做。只想接官方模型，可以直接打开模型设置；要测试社区模型或自己写的工具，才需要从加载插件开始。

## 设置页和终端在看同一份配置吗？

DeepSeek Harness 的命令名是 `dsh`。它采用 Everything is a Plugin 的设计：桌面应用提供 Cordis 运行环境，模型路由、工具注册表和会话管理等能力由插件接入。插件有没有被加载，取决于当前运行实例使用的配置。

| 启动入口 | 默认 profile | 配置目录 |
| --- | --- | --- |
| DeepSeek Harness 桌面应用 | `desktop` | `$DSH_HOME/profiles/desktop` |
| `npx @deepseek-ai/dsh web` | `web` | `$DSH_HOME/profiles/web` |

`$DSH_HOME` 默认为 `~/.dsh/`。同一个 npm 包可以分别装进两个 profile，但在其中一边更新插件或改模型参数，另一边不会自动同步。两边可以引用同一份全局凭证文件；能读到同一把密钥，不代表已经选中了同一个提供商或模型。

刚装好桌面端时，先实际启动一次，让它生成自己的目录。如果 CLI 提示 profile 没有初始化，完成这一步后彻底退出应用，再执行安装命令。直接重试下载并不会补上这一步。

## 用一个社区插件验证桌面端的加载流程

对已经发布的插件，图形界面最方便。在左侧打开 **Settings → Plugins**，输入包名 `dsh-our-free-model`，也可以从推荐列表里找到它。点击 **Install**，等待应用下载依赖；如果界面提示重启，就重启后再回到这一页核对。桌面端的 Web Plugin Manager 会调用应用随附的 `pnpm` 运行时，经由这条路径安装不必在系统里另装 Node.js 和 `pnpm`。

常用终端的话，可以从桌面端顶部菜单 **Manage dsh Command → Install** 注册全局 `dsh` 命令。操作前要结束桌面进程，单纯关掉窗口可能还会留下文件锁：macOS 上应退出应用，Windows 上可以右键托盘图标退出。

```bash
# 换成你要管理的 npm 包名
package_name='dsh-our-free-model'
dsh plugin --profile desktop add "$package_name"
dsh plugin --profile desktop list
```

如果只想复现这个例子，直接使用包名即可：

```bash
dsh plugin --profile desktop add dsh-our-free-model
```

上面两种安装写法选一种执行。列表确认安装成功后，重新启动桌面应用，回到 **Settings → Plugins** 找到插件入口。如果仅为试用，结束后可用下面的命令清理；执行前同样要退出桌面端。

```bash
package_name='dsh-our-free-model'
dsh plugin --profile desktop remove "$package_name"
```

### 装好之后，能用它测什么？

`dsh-our-free-model` 是 GitHub 上受到较多关注的扩展，曾有 44,000+ Star。这款插件适合用来验证模型调用链：无需注册账号，也不用填写 API Key，即可尝试 DeepSeek V4.1 Flash、Kimi K3 等模型。它连接 OpenCode Zen 网关与 Kilo AI 公共网关，实际能选哪些模型，以插件和上游当时提供的列表为准。

- **看请求表现。** 本机看板提供 Token 热力图、输出速率和首字延迟（TTFT）。TTFT 反映的是请求发出到收到首个输出的时间，和收到首个输出之后的生成速度是两回事。统计数据留在本机。
- **让其他客户端共用通道。** 插件对外提供 OpenAI 兼容的本地转发端口，支持自定义 Base URL 的工具可指向这个地址。请求虽然先经过本机，实际推理仍由上游提供。
- **试路由与推理设置。** 插件支持传递 `reasoning_effort`，界面可选 Off、Low、High、Max；也能把几个模型排成降级链，在某一项调用失败时尝试后续模型。

测试时，用一条不含业务数据的短问题就能判断能否拿到回复。公共网关在高峰时可能限制并发，也可能按服务条款记录 Prompt。企业仓库、真实业务数据和其他敏感内容应走组织认可的 API；换用自己的 Key，并不意味着服务方就不会处理或留存请求。

## 模型能选中，但用的是哪条链路？

`dsh` 支持内置厂商渠道，也能连到兼容 OpenAI 接口的网关。在 **Settings → Models** 配好的提供商负责定义请求往哪里发，会话中的模型选择器则负责指定发给哪个模型。排查时分开检查这两处，就能区分是凭证失效，还是模型 ID 填错。

### 手里已有官方密钥：用内置提供商

`deepseek`、`openai`、`anthropic`、`moonshotai` 都是 `dsh` 内置的 Provider ID。有官方 API Key 时，在 **Settings → Models** 选择对应厂商，填入密钥并保存。然后回到会话，在左上角或输入框附近的模型选择器中切换到已启用的模型。这类设置即时使用，无需为切换模型重启应用。

也可以用默认目录下的 `~/.dsh/.credentials.yaml` 集中保存密钥。下面是文件内容示例，实际使用时应把占位值换成有效凭证。

```yaml
# ~/.dsh/.credentials.yaml
DEEPSEEK_API_KEY: 'sk-xxxx...'
ANTHROPIC_API_KEY: 'sk-ant-xxxx...'
```

在 macOS 和 Linux 上，文件建好后可收紧目录及文件的访问权限：

```bash
chmod 700 ~/.dsh && chmod 600 ~/.dsh/.credentials.yaml
```

`700` 让该目录只有所有者可以访问，`600` 则把凭证文件的读取和写入限制为所有者。桌面与 Web 的提供商可以引用这里的凭证，但两边仍应分别检查模型和默认项。

### 想从一个端点选多家模型：添加 Token173

如果需要在 DeepSeek、Claude、GPT 和 Gemini 等系列之间切换，可以评估兼容网关的模型目录。在 **Settings → Models** 点击 **Add a custom provider**，按下表填写：

| 字段 | 填写内容 |
| --- | --- |
| Provider ID | `token173` |
| Protocol | `OpenAI Chat Completions` |
| Base URL | `https://token173.net/v1` |
| API Key | 从 Token173 令牌管理页面取得的密钥 |

保存后点 **Fetch available models** 查看当前密钥能访问的模型。也可手动选择或填入模型 ID，例如 `deepseek-v4.1-flash`、`claude-5-5-sonnet`；示例用于说明字段写法，实际以网关返回的列表及令牌权限为准。把目标模型设为新会话的默认项，再开一个会话，发一条短请求确认能返回内容。模型列表拉取成功，只说明可以读取目录，不能代替对单个模型的调用验证。

如果要批量管理桌面端配置，可以把凭证放在 `~/.dsh/.credentials.yaml`，并在 `~/.dsh/profiles/desktop/cordis.patch.yml` 里声明自定义路由节点。界面上的 Provider ID 用来区分通道，模型 ID 则要与接口接受的名称匹配；改动前先保存一份能工作的配置，排错时更容易定位是哪个字段出了问题。

一组 Base URL 和密钥能减少维护多套凭证及分开对账的工作。如果本地能直连托管网关，也可以省下系统级 TUN 或代理环境变量方面的配置。至于连接会不会中断、TTFT 能否改善，以及代码重构或文档解析任务能跑多少并发，都取决于本地到网关的网络、上游负载和账户配额。准备接真实项目时，用计划采用的模型和负载试跑，并核对转发服务的数据保留政策。

## 插件还没发包，怎样调试本地源码？

有源码、没有 npm 包时，可以用 Cordis 补丁声明要插入的插件节点。发布版桌面程序和源码启动的 Web 环境走不同的入口：桌面调试通常编辑 `~/.dsh/profiles/desktop/cordis.patch.yml`；`--patch` 的启动示例用于源码仓库里的 Web 模式。桌面端修改完自己的补丁后，需要重开应用才能按新的配置加载。

例如，新建 `my-plugin-patch.yml`，把 `name` 对应的字符串换成插件入口文件的绝对路径：

```yaml
- insert:
    - id: my-plugin
      name: '/绝对路径/到/你的插件/src/my-plugin.ts'
```

如果选源码 Web 模式，就在仓库环境中运行：

```bash
pnpm dsh web --patch ./my-plugin-patch.yml
```

补丁里的 `id` 标识配置节点，`name` 在这里指向要装载的模块。调试时，可以先让模块只做一件事：在 `apply` 被调用时打印日志。这样日志一出来，就能确认路径和加载过程已连通，再加真正的业务逻辑。

```typescript
import type { Context } from '@deepseek-ai/cordis'

export const name = 'my-plugin'

export function apply(ctx: Context) {
  console.log('[my-plugin] Cordis 已调用 apply')
}
```

如果扩展要往工作台注册工具，就让 `inject` 明确声明依赖。Cordis 会等声明的服务准备好，再执行 `apply`；因此不需要自己轮询工具注册表。下例注册了一个接收姓名、返回问候语的 `hello` 工具：

```typescript
import type { Context } from '@deepseek-ai/cordis'
import { defineTool } from '@deepseek-ai/dsh-tools'

export const name = 'my-tool'
export const inject = ['tools']

export function apply(ctx: Context) {
  ctx.tools.register(defineTool({
    name: 'hello',
    description: '按姓名生成问候语',
    parameters: {
      name: {
        type: 'string',
        required: true,
        description: '要问候的人',
      },
    },
    output: { schema: { type: 'string' } },
    async execute(args) {
      return `你好，${args.name}！`
    },
  }))
}
```

日志能出现、工具却找不到时，先核对补丁指向的是注册工具的入口，再确认宿主是否提供 `tools` 服务。准备让同事安装时，可以发布成普通 npm 包，让包入口导出符合 Cordis 约定的 `apply`。对方用前面的 `add` 命令，将示例包名换成你发布的包名即可。

## 从故障现象缩小范围

| 看到的现象 | 可以先检查什么 |
| --- | --- |
| CLI 找不到桌面 profile | 启动桌面应用一次，随后彻底退出，确认命令带有 `--profile desktop`。 |
| CLI 列出了插件，界面却找不到入口 | 核对列表来自 `desktop`，再看 **Settings → Plugins** 的错误提示；涉及宿主服务的插件可能要重启后才会加载。 |
| 模型出现在列表里，但发消息失败 | 查看 **Settings → Models** 的报错，再查协议、Base URL、模型 ID 和密钥授权；测试时开个新会话，确认选到了预期模型。 |
| 装第三方扩展后，应用启动即崩溃 | 如果出现原生恢复对话框，选择「禁用第三方插件并重启」，先恢复工作台，再定位触发故障的扩展。 |

如果工作台已能正常使用，想找更多扩展，可以顺着 [GitHub 的 dsh-plugin 话题](https://github.com/topics/dsh-plugin) 查看项目，例如侧边栏扩展 `dsh-better-sidebar`，或视觉识别桥接工具 `ModLens`。想交流具体配置，也可以到 GitHub Discussions 或官方 Discord（`discord.gg/4MrtZUhpxg`）找使用案例。发布自己的扩展时，把 `dsh-plugin` 加进 `package.json` 的关键词，再给仓库加上同名 Topic，别人就更容易搜到。

判断桌面工作台是否配好，用两个结果就够直观：插件在 `desktop` 的配置中可见，新会话能通过预期的提供商返回响应。体验阶段拿公共通道跑一条短消息，开发阶段用补丁和日志检查模块入口，正式项目再根据模型权限、配额和数据条款选定官方 API 或自定义通道。这样下次换插件或换模型时，只需重测发生变化的那一段。
