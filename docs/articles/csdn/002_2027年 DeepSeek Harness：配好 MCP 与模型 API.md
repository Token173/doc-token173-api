> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness：配好 MCP 与模型 API

> **摘要**：升级 DeepSeek Harness 后找不到 MCP 入口，或者桌面端改完配置、Web UI 却毫无变化？这篇教程从确认当前 Profile 入手，演示如何启用连接器、迁移已有工具，并接入官方模型 API 或兼容网关，再用常见报错定位凭据、协议和工具加载问题。

> **标签**：人工智能 / DeepSeek Harness / MCP / 大模型API / YAML配置

---

装上 **DeepSeek Harness** 桌面版 `dsh-v0.3.0-rc.4`（发布于 2027 年 1 月 17 日），在设置里填了模型 Key，聊天已经能出结果，为什么还是找不到添加 MCP 的地方？再打开 Web UI，为什么桌面上刚存好的配置也没出现？这两个现象要分开查：MCP 面板由实验性插件控制，而 Desktop 和 Web UI 默认读取各自的 Profile。模型能回复，只说明推理接口已通；工具能否注册、模型能否发起工具调用，还需要分别验收。

## 改之前，确认当前进程读的是哪份配置

DeepSeek Harness 用 Cordis 管理插件，界面上的操作会写回相应配置。需要批量调整或追查保存结果时，先找 `$DSH_HOME`：默认情况下，macOS 和 Linux 使用 `~/.dsh`，Windows 使用 `%USERPROFILE%\.dsh`。如果启动环境另设了 `$DSH_HOME`，就沿实际目录查，不要按默认路径找文件。

| 要找的内容 | 去哪里看 | 如何判断改对了地方 |
| --- | --- | --- |
| 桌面端的 MCP 和自定义模型 | `$DSH_HOME/profiles/desktop/cordis.patch.yml` | MCP 行的 ID 形如 `mcp-server-<名称>`；模型路由看 `llm-pi-ai` |
| Web UI 的对应设置 | `$DSH_HOME/profiles/web/cordis.patch.yml` | 在 Web UI 验证时，对照 `web` 目录下的文件 |
| 希望各 Profile 都加载的补丁 | `$DSH_HOME/cordis.patch.yml` | 改动面向所有 Profile，适合有意共享的配置 |
| Token 和模型 API Key | `$DSH_HOME/.credentials.yaml` | 补丁里保存引用名；保存密钥后，界面不会重新显示明文 |

macOS 上的 `~/Library/Application Support/@deepseek-ai/dsh-desktop` 和 Windows 上的 `%APPDATA%\@deepseek-ai\dsh-desktop` 容易让人找错地方。这两个目录用于桌面外壳的更新状态；查模型、工具与凭据时，应回到 `$DSH_HOME`。如果同一套工具确实要同时给桌面端和 Web UI 使用，可以将需要共享的插件补丁放到全局文件，凭据仍由统一的凭据库管理。

## 模型先跑通：官方直连还是兼容网关？

打开「设置 → 模型」。如果日常只用 DeepSeek，直接在内置 DeepSeek API 卡片填入官方 Key 并保存。已经买了厂商套餐，则到「添加模型提供商」里找对应的订阅路由。例如，阿里云百炼个人 Token Plan 可选 `qwen-token-plan-individual`，填入对应的 `sk-sp-` Key 后会加载内置模型目录。这里有个容易混淆的计费边界：这种 Key 用于抵扣模型调用的 Credits；如果同时调用百炼的按量 MCP 服务，还要单独配置按量付费 Key。

官方接口没有对应的内置选项时，也可以走「自定义模型 API」，根据厂商给出的协议、Base URL 和 Key 填写。多厂商模型横向对比同样适用这个入口。例如，可以把 **Token173** 配成一个 OpenAI 兼容提供商，让工作区通过同一地址切换模型。官方提供商与自定义网关可以并存，给网关分配独立的小写 ID，保存后在模型选择器中切换即可。

| 你的主要需求 | 适合的接法 | 接入前要核对的内容 |
| --- | --- | --- |
| 主要使用一家厂商，或已购买官方套餐 | 内置提供商、官方订阅路由或官方自定义端点 | Key 的适用范围、套餐权益、模型目录 |
| 经常切换多家模型，或希望按项目分配调用额度 | OpenAI 兼容的托管网关 | 目标模型的实际 ID、计费方式、图片输入和函数调用兼容性 |

聚合接法的维护收益在于统一协议和鉴权，降低接入多个低频测试模型的成本。是否采用按 Token 用量结算，以及能否按部门分发 Key、限制额度或做通道故障切换，要以所用服务的实际能力为准。

### 把 Base URL、协议和模型 ID 对齐

在网关控制台创建令牌，并记下已经启用的模型 ID。回到 Harness，进入「设置 → 模型 → 添加模型提供商 → 自定义模型 API」，按下面的值登记：

| 字段 | 示例或填写规则 |
| --- | --- |
| Provider ID | `token173`，避免与内置 ID 重名；已经有会话引用时，保留原来的标识 |
| API 协议 | `OpenAI Chat Completions`，配置中的协议值是 `openai-completions` |
| Base URL | `https://token173.net/v1` |
| API Key | 控制台签发的令牌 |
| 模型目录 | 填平台启用的模型 ID，而不是展示名称 |

保存后，先选中该提供商下的目标模型，发送一条不依赖工具的文本消息。若这一步失败，没必要先改 MCP：`MISSING_CREDENTIAL` 表示要查凭据引用，尤其是 `apiKeyEnv` 和凭据库键名的大小写，以及环境变量是否在进程启动前就已导出。遇到 `401`，优先核对 Key 和所属分组的权限；遇到 `404`，检查 Base URL 是否包含 `/v1`、模型 ID 是否可用，以及该提供商是否要求手工补录模型目录。

### 文本能回复，传图或推理参数仍报错怎么办？

手工录入的模型 ID 默认只声明 `[text]`。如果上游模型确实支持图片，可以在提供商上设置 `defaultInput: [text, image]`，也可以只给某个模型设置 `input: [text, image]`。这只是输入能力声明，不能让上游只支持文本的模型处理截图。

需要直接维护 YAML 时，可把下面的键值写进 `$DSH_HOME/.credentials.yaml`，并将示例值换成真实令牌。在使用默认目录的 macOS 或 Linux 上，用后面的命令限制目录和凭据文件权限；自定义了目录就对实际路径执行。

```yaml
TOKEN173_API_KEY: 'sk-your-api-key'
```

```bash
chmod 700 ~/.dsh && chmod 600 ~/.dsh/.credentials.yaml
```

再编辑当前 Profile 的 `cordis.patch.yml`。已有 `llm-pi-ai` 条目时，把 `token173` 合并到现有的 `providers` 下，保留其他模型路由。

```yaml
- id: llm-pi-ai
  config:
    providers:
      token173:
        displayName: Token173
        apiKeyEnv: TOKEN173_API_KEY
        api: openai-completions
        baseURL: https://token173.net/v1
        defaultInput: [text, image]
        compat:
          supportsDeveloperRole: false
          maxTokensField: max_tokens
          thinkingFormat: deepseek
        models:
          - id: '<your-model-id>'
```

示例里的兼容项按接口实际表现取舍：网关拒绝 `role: "developer"` 时，设置 `supportsDeveloperRole: false`；如果端点接受的是 `max_tokens`，却不接受 `max_completion_tokens`，就通过 `maxTokensField` 指定字段。推理模型的思考开关需要按 DeepSeek 格式传递时，再使用 `thinkingFormat: deepseek`，上游也必须支持相应格式。Harness 会监视 Profile 补丁，多数文件改动会在后续请求中体现。若 Key 来自终端环境变量，改好值后重启进程再验证。遇到旧教程指向 `~/.dsh/settings.yaml`，这版应优先按当前 Profile 的补丁排查。

## 让面板出现，再选一种方式添加工具

在 `dsh-v0.3.0-rc.4` 中，图形面板由 `@deepseek-ai/dsh-client-ui-connectors` 提供，初始状态为关闭。进入左下角「插件」，也可以从「设置 → 插件管理」过去。在「实验性插件」找到「连接器」并打开开关，再切到「已安装」侧栏。此时，「内置」和「实验性」之间会出现一个新的「连接器」分组。Linear、Notion、腾讯文档、飞书、企业微信、腾讯会议和钉钉这七个官方连接器会列在这里，下方还有自定义服务器列表。

点击分组标题旁边的 **+**，选择「添加 MCP 服务器」。填哪些字段，取决于工具运行在哪里。

| 传输方式 | 表单怎么填 | 保存前检查 |
| --- | --- | --- |
| 远程 `streamable-http` | 提供以 `http://` 或 `https://` 开头的端点；鉴权可选无、Bearer 或 OAuth，也可加自定义请求头 | OAuth 的 Client ID 和 Scope 可按服务要求填写 |
| 本地 `stdio` | 填可执行命令（如 `npx`），每行一项启动参数；按需设置环境变量和工作目录 | 进程使用当前系统用户权限，未隔离在沙箱中；确认命令及依赖来源后，勾选安全确认项 |

保存后，在条目上点「测试连接」。看到「连接成功，共 N 个工具」，说明宿主已经完成握手，并拿到了工具列表。记下这个数量：如果聊天时仍然不调用工具，接下来就可以检查工具如何暴露给模型，以及当前模型是否支持函数调用。

### 旧客户端里已经配过，哪些字段值得直接迁过来？

从 `dsh-v0.3.0-rc.1` 起，点 **+** 后选择「导入 MCP 服务器」，连接器会依次尝试以下五种配置来源。导入的重点是服务器名称、URL 或启动命令，这样不必把每个端点和参数逐项抄进表单。

| 来源客户端 | 配置位置和读取范围 |
| --- | --- |
| Codex | 优先考虑 `CODEX_HOME`，默认文件是 `~/.codex/config.toml`；解析 TOML 时跳过其内部使用的 `node_repl` 与 `computer-use` |
| Claude Code | 识别 `CLAUDE_CONFIG_DIR`，默认从 `~/.claude.json` 取配置；会检查 `mcpServers` 和 `projects.<dir>.mcpServers` |
| Kimi Code | 使用 `KIMI_CODE_HOME` 指定的目录，或默认的 `~/.kimi-code/mcp.json` |
| ZCode | 从 `~/.zcode/cli/config.json` 读取 `mcp.servers` |
| Antigravity | 从 `~/.gemini/config/mcp_config.json` 读取 `mcpServers` |

导入后建议逐条打开、补齐、测试。环境变量、自定义请求头、Token 和 OAuth 参数不会被复制，因此条目出现后仍可能连不上。如果候选项无法勾选，检查是不是旧的 `sse`、`ws` 传输，或 URL、启动参数是否含有 `${...}` 模板；解析器会拒绝导入这类条目。还要留意 Claude Code 的项目级配置：导入后它会成为当前桌面 Profile 下的通用条目，新会话也能看到。若这个服务本来只面向某个项目，先判断是否适合扩大使用范围。

## 用补丁批量维护两种 MCP 服务

管理多台服务器，或需要设置表单没开放的 `startupTimeoutMs`、`toolLoading: on-demand` 时，直接改当前 Profile 的补丁更合适。如果从 CLI 启动 Web UI，还能通过 `--patch` 为本次运行加载额外配置。下面的命令依赖当前目录下存在示例文件，可在包含该文件的项目根目录执行。

```bash
dsh web --patch "$PWD/apps/cli/config/examples/mcp-memory/memorix.cordis.yml"
```

下面这段 YAML 插入两条独立插件行。第一条通过 `npx` 启动内存服务，第二条通过 HTTP 连接远端。使用时请替换文件路径和远程地址，并在凭据库中提供 `MCP_REMOTE_DEMO_TOKEN`。

```yaml
- insert:
    - id: mcp-server-local-demo
      name: '@deepseek-ai/dsh-mcp-manager/server'
      config:
        serverName: local-demo
        transport: stdio
        command: npx
        args: ['-y', '@modelcontextprotocol/server-memory']
        env:
          MEMORY_FILE_PATH: '/path/to/memory.jsonl'
        toolLoading: on-demand

    - id: mcp-server-remote-demo
      name: '@deepseek-ai/dsh-mcp-manager/server'
      config:
        serverName: remote-demo
        transport: streamable-http
        url: https://mcp.example.com/mcp
        headers:
          Authorization: 'Bearer ${credential:MCP_REMOTE_DEMO_TOKEN}'
```

`serverName` 须符合 `[A-Za-z0-9_-]{1,32}`。如果把远端条目改为 OAuth，且没有指定 `oauth.credentialKey`，名称的约束会收紧至 `[a-z][a-z0-9-]*`；此时应移除手工写入的 `Authorization` 头，避免重复设置。

手改补丁后，如果界面显示「无法识别的条目」，重点看这行的结构。`@deepseek-ai/dsh-mcp-manager/server` 作为独立插件行时，使用外层 `disabled: true` 来禁用；`enabled: false` 属于 `mcp-manager` 插件的 `servers` 字典，放错层会导致校验失败。旧配置中的 `!!js` 也值得检查：它会被解析成 `__jsExpr`，这种条目在界面中会被标记，且不能通过表单编辑。

本地命令在终端能跑，放进连接器却说缺 Key？桥接器启动 `stdio` 子进程时，会过滤父进程里所有 `DSH_*` 变量，也会过滤名称中含 `KEY`、`PASSWORD`、`SECRET` 或 `TOKEN` 的变量。把工具需要的变量显式配到条目的 `env`，敏感值可以通过 `${credential:...}` 引用。仅在终端 `export` 该变量，并不能保证 MCP 子进程继承它。

## 两边都连得通，为什么模型还是没调用工具？

先看模型请求实际收到的工具名。Harness 按 `mcp__<serverName>__<rawName>` 生成名称，采用的是配置中的 `serverName`，不是服务器握手时报告的 `serverInfo.name`。两台服务器都提供 `search`，在模型侧仍然是两个带不同前缀的工具。如果调试时按裸名找，很容易误以为注册失败。

如果服务器挂得多，工具描述会占去一部分上下文。给不必每次都展开的服务器设置 `toolLoading: on-demand` 后，系统提示词先放目录索引，Agent 可通过 `mcp__<serverName>__load_tools` 再取具体定义。此时一开始只看到加载入口属于预期行为。能读取工具列表但始终没有调用，还应核对当前选中的模型和接口路由是否支持函数调用；兼容同一个聊天协议，并不意味着所有模型都具备相同的工具能力。

实际部署时，可以把频繁调用的轻量工具留在本机，通过 `stdio` 启动；需要在线鉴权、访问隔离数据库或供团队使用的服务，可以放到 `streamable-http` 端点。模型供应商与 MCP 的运行位置可以独立选择。

| 接入方 | 模型接口 | 和 MCP 搭配时怎么分工 |
| --- | --- | --- |
| DeepSeek 官方接口 | DeepSeek Messages、OpenAI 兼容接口 | 用官方 Key 跑推理，工具由 Harness 挂载到本机或第三方端点 |
| 阿里云百炼 | OpenAI 兼容接口、Responses API | 可选 MCP 广场或托管工具；模型订阅和按量 MCP 服务要核对各自的 Key |
| 火山方舟 | OpenAI 兼容接口、Responses API、Function Calling | 云端编排可在 Managed Agents 中声明 `mcp_servers` URL，并由 Vaults 注入凭据 |
| Token173 | OpenAI 兼容接口 | 通过 `https://token173.net/v1` 接入模型；工具仍由 Harness 配置本地命令或远程服务 |

下面这两个地址只是用来区分配置项，实际接入时要分别换成模型服务与 MCP 服务的真实地址。

```text
模型 Base URL：https://api.example.com/v1
远程 MCP URL：https://mcp.example.com/mcp
```

给新工作区做验收时，可以选一条最短的回归路径：发一条纯文本消息确认模型路由，点一次连接测试确认工具清单，再发一条明确需要工具的请求观察调用。如果只在 Desktop 或 Web UI 的其中一端失败，就对照两个 Profile；如果切换模型后才失败，就检查新路由的工具调用能力。把这几步分开验证，下次换 Key、换模型或迁服务器时，就能直接找到该改的地方。
