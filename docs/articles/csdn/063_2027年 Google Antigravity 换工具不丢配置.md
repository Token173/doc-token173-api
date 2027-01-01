> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Google Antigravity 换工具不丢配置

> **摘要**：把 Claude Code、Codex 和 Cursor 的配置搬进 Google Antigravity，真正费时间的是导入后的验收。本文从项目规则串用、MCP 看得见却连不上等问题入手，梳理配置转换、权限重建、插件回滚和模型 API 接入的排查顺序。

> **标签**：人工智能 / 运维 / Antigravity / MCP / AI编程工具

---

迁移 AI 编程工具时，最容易误判的一步是看到插件列表里多了一项，就以为旧工作流已经能用了。实际上，规则可能已经生效，却跑到了别的仓库；MCP 服务器可能已经登记，却没有拿到访问令牌；原来会在特定时机跑的检查脚本，也可能根本没被带过来。排查这三类问题，要分别看配置作用域、连接状态和运行时权限。

下面以标注日期为 **2027 年 1 月 9 日**的 **Google Antigravity v2.30.0** 为配置基准。该日期和版本能力未独立核实，操作前请以本机 App、CLI 和官方发布说明为准。验收顺序可以先定下来：先隔离项目配置，再导入和验证组件，最后单独切换模型入口。这样出现问题时，不必同时排查插件和 API。

## 先确定哪些配置能跨仓库使用

导入器会读取源配置，解析后按 Antigravity 的格式生成插件。`~/.claude/`、`~/.codex/` 和 `.cursor/` 等来源目录保持原样，转换产物则落在 `~/.gemini/config/plugins/<plugin-name>/`。插件可以独立启停，适合让旧工具和新工具并行一段时间，也为试迁移留出了回退路径。

麻烦在于，源文件属于哪个仓库，和转换后的插件会在哪里加载，是两回事。插件通常装在用户级目录下。一个只该在服务端仓库使用的 MCP，或者只适用于某个项目目录的规则，塞进全局插件后就可能出现在其他工作区。扫描前先打开要迁移的工作区，把条目分成两组：可跨项目复用的配置交给导入器；依赖仓库路径、账户或项目约定的条目，确认时单独审核。全局配置可以直接扫描。

落盘后的 `mcp_config.json`、`skills/`、`agents/` 和 `rules/` 分别承接服务器配置、技能、子 Agent 和规则。自定义斜杠命令也是可迁移项，但会按 Agent Skills 开放标准收进 `SKILL.md`，调用时仍可使用 `/<name>`。至于 lifecycle hooks、工具 allow-list 和审批流，它们决定何时执行、允许谁执行，得在目标环境重新配置。

## 从导入预览里找转换差异

入口在 Antigravity App 首页的 **Bring over my setup from other Agentic Developer Tools**，也可在对话中输入 `/migrate-agent-settings`。预览可以先核对来源，再看目标文件和跳过项。扫描摘要会隐藏 API Key 和 Authorization 请求头里的敏感信息；看到脱敏值只能说明报告没有展示明文，连接是否可用还要另测。

| 来源 | 预览时到哪里查 | 转换结果与容易漏掉的变化 |
| --- | --- | --- |
| Claude Code | 全局 `~/.claude.json`、工作区 `.mcp.json`，以及 `skills/`、`commands/`、`agents/`、`CLAUDE.md` | MCP 写入 `mcp_config.json`，命令并入 `skills/`，子 Agent 放入 `agents/`；`CLAUDE.md` 对应 `rules/claude.md`，会设置 `trigger: always_on` 并移除源工具的专有声明 |
| Codex | `~/.codex/config.toml` 的 `[mcp_servers]`、`skills/`、`prompts/` 及全局 `AGENTS.md` | 产物包括 `mcp_config.json`、`skills/` 和 `rules/codex.md`；工作区 `AGENTS.md` 可由目标工具直接识别，重复导入没有必要；有重名的 MCP 会加 `codex-` 前缀 |
| Cursor | `~/.cursor/mcp.json`、工作区 `.cursor/mcp.json` 和 `.cursor/rules/*.mdc` | MCP 汇入 `mcp_config.json`，`.mdc` 转成 `rules/<rule>.md`；项目规则可能随插件全局加载，超过 24 KB 的单条规则会被跳过，界面内保存的全局用户规则不在自动扫描范围内 |

### Claude Code：参数能传进去，工具也要能对上

看到旧命令的名字还在，别省掉带参数试跑这一步。`commands/*.md` 会写成 `skills/<cmd>/SKILL.md`；原来的 `$ARGUMENTS` 和 `$1` 则换成自然语言形式的参数说明。如果命令原本依赖参数顺序，导入后最好用一个有代表性的输入核对技能是否取对值。

`agents/*.md` 里的系统提示词会保留，`model` 和 `color` 不会随定义保留，子 Agent 会设置为 `subagent: true`，以后台子任务的方式运行。原来的工具声明会映射到 `read_file`、`edit_file`、`run_command` 等目标工具。这一步处理的是工具对应关系；哪些操作可以直接执行，仍以目标环境的权限配置为准。

还有一类条目容易被误以为丢失：装在 `~/.claude/plugins/` 的第三方插件不走 App 的普通扫描，需从终端单独处理：

```bash
agy plugin import claude
```

### Codex：插件有配置，连不上时先查凭据

Codex 的本地 `stdio` MCP 会把 `command`、`args`、`env` 和 `cwd` 映射到 `mcp_config.json`，远程 HTTP 配置也写入同一个文件。若导入后本地进程起不来，先对照生成的命令、参数和工作目录；若只有远程服务失败，再查看它需要的环境变量和请求头。

`bearer_token_env_var` 与 `env_http_headers` 会被转换成 `${VAR}` 形式的引用。遇到这类配置，新插件默认停用；到插件面板补齐实际密钥后，再手动启用。排查时也别漏看名称：若导入器为同名服务器加了 `codex-` 前缀，原提示词里硬编码的旧名称就需要更新。

### Cursor：验证规则在该触发时触发

`.mdc` 导入后，决定加载时机的是转换后的 frontmatter。只比较 Markdown 正文，很容易忽略规则触发条件的变化。

| Cursor 元数据 | 目标触发方式 | 验收时看什么 |
| --- | --- | --- |
| `alwaysApply: true` | `trigger: always_on` | 是否真应该在每个会话里加载，尤其是原本属于单个仓库的条目 |
| 非空 `globs` | `trigger: glob` | YAML 列表转成逗号分隔的字符串，花括号模式会展开；用匹配和不匹配的路径各试一次 |
| 仅有 `description` | `trigger: model_decision` | 描述是否足以让模型判断何时选用这条规则 |
| 上述条件都没有 | `trigger: manual` | 需要时能否手动调用，别把它当成常驻规则 |

只适用于当前仓库的规则，可以在导入确认页取消勾选，然后把整理后的文件放在项目根目录的 `.agents/rules/` 下。如果暂时仍以 Cursor 为主，也可以在 Cursor 安装 Antigravity 官方扩展，共用 `~/.gemini/config/` 下的配置，再决定哪些工作流需要切换。

## 把 Skipped 当作待办单

预览里的 **Skipped** 值得逐项过一遍。有些项只是换了存放位置，有些会牵涉执行权限或者协议兼容。按问题成因处理，比在迁移后的插件目录里盲找文件快。

| 待处理项 | 限制在哪里 | 建议怎么补 |
| --- | --- | --- |
| `~/.claude/settings.json` 中的 hooks 和权限设置 | 目标的事件、工具名及 allow-list 写法与源配置不同 | 到 Lifecycle hooks 和 Permissions 面板重建；先验证事件能触发，再核对脚本与命令的授权范围 |
| 旧式 SSE 远程 MCP | 目标的远程连接使用 Streamable HTTP | 优先升级服务端；暂时无法升级时，评估通过本地 `stdio` 桥接 |
| 大于 24 KB 的单条规则 | 单个 Rule 有体积限制 | 按职责拆成较短的规则，或者把低频长文档放入 Skill，等需要时才加载 |
| Cursor 界面里的全局用户规则 | 文本在本地 SQLite 数据库内，扫描目录拿不到 | 从设置界面复制文本，筛掉只适用于旧环境的内容，再写入 Antigravity Rules |
| 工作区专用的 MCP 和规则 | 插件的默认安装位置是用户级目录 | 确认时排除不应共享的 MCP；把仓库专属规则留在 `.agents/rules/` |

选择 SSE 桥接时，下面这段可用于启动本地桥接进程。填入实际的 SSE 服务地址；若配置进 MCP 插件，则把命令和参数分别写入对应字段。终端里进程能启动只是第一步，最终还要在客户端实际列出或调用工具。

```bash
read -r -p 'SSE URL: ' migration_sse_url
npx -y mcp-remote "$migration_sse_url"
```

## 验收分两轮：先看结构，再跑工作流

下面用 `migrated-settings` 举例。运行列表命令确认插件名；如果实际名称不同，替换后续命令里的目录和名称。先检查结构，能避免把 frontmatter 或 JSON 格式错误误判成模型不遵守规则。

```bash
# 核对导入结果与插件名称
agy plugin list

# 检查 JSON、规则元数据和 MCP 配置
agy plugin validate ~/.gemini/config/plugins/migrated-settings
```

结构验证通过后，挑一条常用链路做回归：调用一个带参数的 Skill，让它使用一项 MCP 工具，再打开另一个仓库，确认项目专用规则没有跟过去。运行中需要盯住三处：

1. **工具引用。** MCP 名称会带上插件前缀，格式为 `<plugin-name>_<server-name>`。如果服务器名此前已经被改过，直接从客户端核对展示的名称，再更新提示词和子 Agent 里的引用。
2. **规则开关。** 检查 `rules/` 下的 `trigger`，有效值为 `always_on`、`model_decision`、`glob` 和 `manual`。出现跨仓库加载时，优先核对规则文件所在目录和触发值。
3. **定制上下文预算。** 启用的 Skills、子 Agent、workflows 和 MCP 工具共享 **20,000 tokens** 的 customization budget。超出后，较大的 Skill 可能被压缩成只显示名称的索引项。遇到条目还在、详情却没加载的情况，先停掉低频插件，再检查是否真有文件缺失。

如果新配置打乱了日常工作流，可以先停用插件进行对照；确认不再需要这批导入产物时，再执行卸载。两项操作都针对目标插件，源工具的配置不会随之删除。

```bash
# 暂时关闭导入产物，便于定位问题
agy plugin disable migrated-settings

# 确认不再保留该插件时执行
agy plugin uninstall migrated-settings
```

## 最后切模型入口，别把授权和协议混在一起

插件迁移已经通过回归后，再决定模型请求走哪条链路。官方渠道有两种常见用法：一种是通过终端或客户端用 OAuth 登录 Claude Pro/Max、ChatGPT Plus/Pro 或 Google AI Pro/Ultra 等支持的账号，使用相应客户端的订阅权益；另一种是在官方控制台申请 API Key，用 `ANTHROPIC_API_KEY`、`OPENAI_API_KEY` 或 `GEMINI_API_KEY` 配置直连，费用按对应 API 费率计算。订阅登录和 API 计费需要分别核对。

若团队需要在几个模型生态之间切换，也可以把 **Token173** 作为自定义接口的候选，统一填写入口 `https://token173.net/v1`。先用小请求验证鉴权、模型标识和流式输出，再把同一入口放进常用 Agent 工作流。不同客户端对路径拼接和接口协议的要求并不相同，能填入 Base URL 并不代表所有模型都能直接调用。

Claude Code 可先在当前 shell 中配置地址和密钥。示例中的密钥为占位值，使用前需换成实际密钥：

```bash
export ANTHROPIC_BASE_URL="https://token173.net/v1"
export ANTHROPIC_API_KEY="sk-your-relay-key"
```

如果请求返回路径错误，先检查客户端最终拼出的请求路径，以及服务端是否兼容 Anthropic 接口；如果返回鉴权错误，再核对生效的密钥。Cursor 或 Antigravity 的当前版本若提供 **Custom Base URL** 或 **OpenAI-Compatible Endpoint**，可在相应模型配置处填写地址和密钥，随后以一次真实模型请求确认配置。

Codex 则可在 `~/.codex/config.toml` 中配置自定义 provider。下面假设该入口支持 Codex 所需的 Responses 接口；已有配置时，应合并到现有文件，避免重复定义同名项。

```toml
model_provider = "token173"

[model_providers.token173]
name = "Token173"
base_url = "https://token173.net/v1"
env_key = "TOKEN173_API_KEY"
wire_api = "responses"
```

```bash
export TOKEN173_API_KEY="sk-your-relay-key"
```

选聚合入口时，可以拿现有工作负载做对照。网络方面，实际测一下长上下文请求和并发流式输出，看看跨境链路、支付条件和客户端配置是否更容易管理；费用方面，核对 Claude、GPT、Gemini 的实际可用清单、按量计费（Pay-as-you-go）口径和支付方式。生产团队还应单独核实限流、负载均衡、数据处理条款和私有化部署条件。这些都取决于实际服务与套餐，不能从一个 Base URL 推断。接口入口：[Token173](https://token173.net/v1)。

最终留下的迁移插件，应该能在新仓库打开时保持安静，在常用仓库里找到该用的工具，并且能随时停用做对照。让这三个结果先稳定下来，再逐个拣回低频 Skill、旧命令和历史规则；没有明确使用场景的条目，可以继续留在旧环境里。
