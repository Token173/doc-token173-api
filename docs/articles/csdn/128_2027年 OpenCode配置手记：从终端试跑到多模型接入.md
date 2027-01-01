> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 OpenCode配置手记：从终端试跑到多模型接入

> **摘要**：用 OpenCode 打开项目之后，真正要决定的是代码发往哪里、用量记在哪个账户。本文从安装与终端试跑写起，比较免费模型的数据条款、已有订阅的复用方式，以及 Go 和 Console 的计费差别，再用 Token173 演示 v2 配置、密钥注入和模型切换。

> **标签**：人工智能 / Agent / OpenCode / OpenAI兼容接口 / 终端工具

---

第一次在项目根目录敲下 `opencode`，我建议先别让智能体改代码。让它读一下目录，找出应用入口和测试命令，就足够完成一次试跑。这个小任务能帮你确认三件事：终端启动的是不是预期版本，请求实际发给了谁，以及当前智能体有没有权限动工作区。第一件事靠安装渠道，第二件事看模型来源，第三件事则由 OpenCode 的运行模式决定。

OpenCode 是运行在终端里的开源编程智能体，仓库在 `anomalyco/opencode`。它的客户端和模型服务可以分开选：同一个终端界面里，既能用免费模型，也能登录已有账号，或者换成自己配置的兼容接口。按 2027 年 1 月的资料口径，仓库约有 22.5 万 Star，记录的最新版本为 v1.19.5，发布于 1 月 28 日。安装示例则使用文档中的 v2 渠道。仓库版本记录和安装入口需要分别看，实际部署时以官方页面和本机安装结果为准。

### 先确认终端里跑的是哪一套

遇到配置明明写对了、客户端却没加载的情况，我会先看安装来源。2027 年 1 月之前的教程里常见旧仓库名 `sst/opencode` 和 npm 包 `opencode-ai`；按这里的 v2 文档操作，npm 要找的是 `@opencode/cli`。这几种方式任选其一，不必装一遍脚本再补一遍包管理器。

```bash
# 官方脚本，二进制默认装进 $HOME/.opencode/bin
curl -fsSL https://opencode.ai/v2/install | bash

# macOS / Linux 上的 Homebrew 渠道
brew install anomalyco/tap/opencode-v2

# 通过 npm 全局安装
npm install -g @opencode/cli

# 使用 mise 管理版本
mise use -g opencode
```

Homebrew 是文档推荐的渠道之一，更新较及时。选 mise 的话，先确认它达到 2027.01.09；旧版 mise 会装到 OpenCode 1。机器上曾装过非常早的版本也要留意，项目 README 建议先清理早于 0.1.x 的旧安装。换过多个渠道时，可以先在终端用 `command -v opencode` 看看当前命令指向哪里，再判断是配置问题还是启动了另一份二进制。

Windows 按文档走独立发行包：x64 机器取 `opencode-windows-x64.zip`，ARM 机器取 `opencode-windows-arm64.zip`，这里不走 Windows 包管理器。想用桌面界面，可以从 `opencode.ai/download` 获取 `opencode-desktop-win-x64.exe`。macOS 也有桌面版，目前列为 Beta，可以用下面的命令安装：

```bash
brew install --cask opencode-desktop
```

在项目目录启动 `opencode` 后，按 `Tab` 切换内置智能体。`plan` 默认以只读方式工作，需要执行命令时会先征询同意；`build` 则具备完整的读写权限。初见一个仓库，我通常先用 `plan` 找入口、理调用关系，等改动范围明确了再切到 `build`。有个容易混淆的点：只读限制的是智能体对本地项目的操作，代码片段能否发送给远端模型，还得看你选的服务和团队规则。

### 把费用、用量和账号放在一张表里看

客户端是免费的，计费发生在模型服务侧。进到 TUI 以后，`/connect` 用于连接服务或授权账号，`/models` 用于从可用列表里挑模型。实际选哪条路，取决于手上的订阅和要跑的任务。

| 模型从哪里来 | 用量记在哪里 | 终端里从哪一步开始 | 常见用途 |
| --- | --- | --- | --- |
| 限时免费列表 | 不收费，遵循各模型的使用限制 | `/models` | 体验界面、试跑个人示例 |
| ChatGPT 或 GitHub Copilot | 已有账号的订阅计划 | `/connect` 后按服务登录 | 已经为相应订阅付费 |
| OpenCode Go | 固定月费，各模型分别算额度 | `/connect` 选择 OpenCode Go | 日常主要使用开源编程模型 |
| 官方 Console 或兼容服务 | 按实际 token 用量结算 | Console 走 `/connect`，自定义服务写 `opencode.jsonc` | 偶尔用，或需要指定的商业模型 |

如果已经有 ChatGPT Plus，可以打开 `/connect`，点 OpenAI，再选 **Sign in with ChatGPT**。用量进入已有计划，界面不展示费用；OpenCode 会给这一路模型设定默认的上下文窗口上限，有需要时可以在配置里关闭这项限制。GitHub Copilot 则在同一个连接菜单里选对应入口。已有订阅的人可以先拿日常任务试一轮，再决定是否另开一个付费账户。

### 免费列表里，先看请求会留下什么

按同一资料时点，官方 Console 有 13 款限时免费的模型。安装后可以直接在 `/models` 里挑，不用先给账户充值。名单里有 Big Pickle、GLM-5.3-Flash Free、DeepSeek V4.1 Flash Free、LongCat 2.5 Free、MiMo-V2.6-Flash Free，以及 Nemotron 3 系列等。它们挨着出现在一张列表上，却适用不同的数据条款。

| 模型 | 发出请求前该知道的事 |
| --- | --- |
| GLM-5.3-Flash Free、DeepSeek V4.1 Flash Free | 标注为零保留，数据不用于训练 |
| LongCat 2.5 Free | 采用零保留，每天最多 100 次请求 |
| Big Pickle、Iceman Free、MiMo-V2.6-Flash Free | 请求数据可能用于模型改进；前两款是未公开具体身份的模型 |
| Flint 40B Free | 数据保留期为 30 天 |
| 三款 Nemotron 免费模型 | 遵循 NVIDIA 的试用条款，请求数据会被记录，勿提交个人或保密信息 |

拿公开示例验证工作流，选哪款通常看手感；换成公司项目，先确认组织允许代码发给对应服务，再评估零保留的选项。零保留描述的是数据留存安排，不能代替对发送范围的判断。比如，让智能体解释一个目录时，也要留意它读入的配置文件是否含有凭据。

免费资格是限时的，未给出结束日期；免费聊天模型的使用范围也限于 OpenCode 客户端，不能把它们当成可供其他程序调用的免费接口。如果团队希望消除误选，可以设置 `OPENCODE_DISABLE_FREE_MODELS=1` 来隐藏这组模型。

### 选了 Go 之后，还要看短窗口

Go 基础版每月 10 美元，覆盖 32 款模型，以开源编程模型为主。Go Plus 每月 40 美元，提高各模型的可用额度；Go Teams 按席位收费，每人每月 20 美元。这里最容易算错的是额度：各模型有各自的月度美元额度，选了哪个模型，就按哪个模型的额度和时间窗口计算。

| 计量窗口 | 可用到该模型月度额度的比例 |
| --- | --- |
| 5 小时 | 20% |
| 一周 | 50% |
| 一个月 | 100% |

例如在基础档，DeepSeek V4.1 Flash 的月额度折合 100 美元，GLM-5.3-Flash 是 60 美元，Kimi K3 是 15 美元。这些数字是对应模型的额度口径，不是可以转给其他模型的充值余额。连续跑一段长任务可能先碰到 5 小时窗口，即使当月还有额度。撞到限制后，可以切去可用的免费模型；如果 Console 账户有余额，也可以打开 Extra Usage，把超出的使用量转为按量计费。

要接入 Go，先去 `opencode.ai/console` 订阅并复制 API Key，回到客户端用 `/connect` 选中 OpenCode Go，然后粘贴密钥。连接成功后通过 `/models` 选择；如果想把默认模型固定在配置文件里，就写成 `opencode-go/<模型ID>`。

官方 Console 的按量方式更适合低频任务，或者必须用某款特定闭源模型的场景。模型用量按原价结算，充值时另有支付渠道费用，每笔为 **4.6% + 0.31 美元**，并且需要海外支付方式。因此对比支出时，除了看 token 单价，也要把充值这一笔算进去。

### 自定义接入：把地址、密钥和模型 ID 对齐

接入 OpenAI 兼容接口时，我会把 `opencode.jsonc` 分成三部分读：`package` 决定用哪个适配器，`settings.baseURL` 决定往哪里发请求，`models` 决定客户端列出哪些模型 ID。API Key 则由 `env` 声明的环境变量提供。这几处各管一件事，遇到问题时也能逐层定位。

个人常用设置可以写进 `~/.config/opencode/opencode.jsonc`。若要为某个仓库单独指定模型，则可以把配置放在项目根目录或 `.opencode/` 目录下。项目层的设置优先于全局层，所以碰到默认模型和预期不一致时，先检查当前仓库有没有自己的配置。

从旧教程复制片段时，留意这三个键的变化：`provider` 在 v2 写作 `providers`，旧的 `npm` 对应 `package`，旧的 `options` 对应 `settings`。下面以 Token173 为例，将 `opencode.jsonc` 写成如下形式。地址使用 `https://token173.net/v1`，模型 ID 仍应与服务后台的可用列表核对。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "token173": {
      "name": "Token173",
      "env": ["TOKEN173_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://token173.net/v1"
      },
      "models": {
        "claude-5.5-sonnet": { "name": "Claude 5.5 Sonnet" },
        "deepseek-v4.1-flash": { "name": "DeepSeek V4.1 Flash" },
        "glm-5.3": { "name": "GLM 5.3" }
      }
    }
  },
  "model": "token173/claude-5.5-sonnet"
}
```

把下面的占位符换成账户密钥，在同一 Bash 会话里导出变量并启动客户端。项目配置可以共享，真实密钥留在运行环境里。

```bash
export TOKEN173_API_KEY="<你的 API Key>"
opencode
```

打开 `/models` 后，先找显示名 `Token173`；配置引用里用的则是节点标识 `token173`。模型都没出现时，检查当前项目加载了哪份配置，以及对象键是不是 `providers`。如果列表里看得到模型、发送时却提示鉴权失败，先核对 `env` 中的名字和当前会话导出的变量；如果只有某个模型不可用，再比对请求使用的 ID 和后台列表。界面里的显示名称写得再准确，也不能替代实际的模型 ID。

兼容服务的用途，是把原本分散在不同厂商账号里的调用集中起来：例如用同一个 Key 按需切换 Claude、GPT 一类闭源模型与 DeepSeek、GLM 一类开源模型。对没有海外支付方式的开发者，可以比较服务支持的支付渠道和实际账单。网络表现也适合用真实任务看，至少测一下首字延迟（TTFT）和长输出是否容易断开，而不是从域名推断。团队按 token 管预算时，还可以确认服务后台能否为成员发放带额度上限的子 Key，把长任务的消耗限制在各自预算内。

### 本机已经在跑 Ollama，可以少配一层

如果只是想让 OpenCode 使用本机 Ollama，默认会探测 [http://127.0.0.1:11434](http://127.0.0.1:11434)。可用模型会直接出现在列表里，通常无需执行 `/connect`。某个模型没出现时，先看它是否具备 completion 能力。Ollama 部署在远端机器时，再把完整地址放到 `settings.baseURL`，并在末尾带上 `/v1`。

我会用同一个小任务收尾：请 `plan` 找出项目入口和测试命令，顺便观察模型有没有出现在预期的服务节点下、请求能否正常返回。这样先验证版本、连通性和权限，再决定要不要切到 `build`。个人试用可以从条款合适的免费模型开始；每天高频使用开源模型，再按真实用量算 Go 的窗口是否够用；有跨厂商需求，就把兼容地址和模型 ID 固定在项目配置中。免费名单、额度与安装入口都可能调整，复现时可以对照以下页面。

资料入口：

- OpenCode 文档：`opencode.ai/docs`
- OpenCode Go 方案与额度：`opencode.ai/docs/go`
- OpenCode 模型服务配置：`opencode.ai/docs/providers`
- GitHub 仓库：[github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)
- 自定义服务接口：`https://token173.net/v1`
