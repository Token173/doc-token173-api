> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness实装手记：先通模型，再挂插件

> **摘要**：给 DeepSeek Harness 接扩展，可以先跑通模型，再按任务挑工具。这份手记从两份可对照的 YAML 配置起步，拆开 Cordis 的三层装配方式，用一张表比较七个办公连接器的执行和授权路径，最后按开发痛点挑社区插件，并给出安装与排查顺序。

> **标签**：架构 / 人工智能 / DeepSeek Harness / Cordis / MCP / 模型API

---

第一次打开 dsh 的 Web 控制台，有三个地方容易看混：模型选择器、外部账号授权页、社区插件发现页。前者管推理，授权页给工具开通业务权限，发现页则负责把扩展包装进当前环境。它们分属不同环节。搜索不到插件时去换模型 Key，或者模型一报错就重装 Connector，都很难碰到真正的故障点。

我更愿意把这套环境当成一条待验收的链路：先让模型回一句话，再让它调一次工具，最后才把工作交给后台任务。这样搭下来，DeepSeek Harness（dsh）的设计也好理解了：深度求索（DeepSeek AI）在 2027 年 1 月开源的这套 Agent 框架，把推理接入、工具调度、上下文处理和办公服务适配都放进了 Cordis 的装配体系。模型表现和插件能力最终会在同一次会话里汇合，但配置时可以逐段验证。

## 先让模型选择器里有一个能用的模型

dsh 通过 `llm-pi-ai` 注册模型供应商。下面的示例走 OpenAI Chat Completions 兼容接口，配置里用 `api: openai-completions` 标明适配方式。需要同时对齐三件事：`baseURL` 指向哪个服务，`apiKeyEnv` 从哪个环境变量读密钥，`models` 里填的 ID 是否由该服务提供。能在页面上选中模型，只说明配置被加载了；真正发过一次请求，才能确认鉴权和模型名也对得上。

如果当前只打算使用 DeepSeek，可以先走官方端点。Web 控制台的「添加第三方提供商」可以填这组参数；部署环境也可以把下面的条目合并到 `$DSH_HOME/profiles/web/cordis.patch.yml`：

```yaml
- id: llm-pi-ai
  config:
    providers:
      deepseek-official:
        apiKeyEnv: DEEPSEEK_API_KEY
        api: openai-completions
        baseURL: https://api.deepseek.com/v1
        models:
          - id: deepseek-v4.1-flash
```

把 `DEEPSEEK_API_KEY` 设置到启动 dsh 的进程环境中，再重启服务。在界面右上角选中已注册的模型，发一条无需调用工具的短消息。配置里只记录环境变量名。如果是服务进程启动的 dsh，要检查的是服务进程能否读到密钥，仅在另一个终端设置变量并不会传给它。

当工作流同时用到多个厂商的模型，配置的重点会从单次连通转向日常维护：换模型要不要改端点，多个 Key 由谁轮换，用量在哪里看。可以保留各家的官方 Provider，也可以把兼容同一协议的模型归在一个聚合 Provider 下。以 Token173 为例，接入地址是 `https://token173.net/v1`：

```yaml
- id: llm-pi-ai
  config:
    providers:
      token173:
        apiKeyEnv: TOKEN173_API_KEY
        api: openai-completions
        baseURL: https://token173.net/v1
        models:
          - id: deepseek-v4.1-flash
          - id: claude-opus-5.5
          - id: gpt-6.2-astra
```

这一段也是 `llm-pi-ai` 的配置。需要同时保留官方直连和聚合接入时，把 `deepseek-official`、`token173` 并列写在同一个 `providers` 映射里。设置 `TOKEN173_API_KEY` 并重启后，逐个试跑准备投入工作流的模型。YAML 中的 ID 是配置示例，可用性以服务端实际开放的模型和账号权限为准。若普通对话通过，下一步可以用同一模型试一次工具调用；两类请求都通了，再启用依赖多轮工具往返的插件。

聚合入口的直接收益是少维护几组端点与凭据。按量计费便于把支出和运行量对照；若团队要求私有化或由内部网关统一管控，则要另行核对部署选项与数据流向。国内节点可能减少跨境链路带来的等待和重试，但对 `dsh-tasks` 这样的长任务，还是要用实际工作区和执行环境跑一遍。能完成一次对话，不等于定时会话里的多轮调用也能顺利收尾。

## 把三个装配入口认清，再动手安装

从加载器的角度看，符合 Cordis 规范、在 npm 包里声明 `dsh.bundle.patch` 的扩展，可以进入 dsh 的装配流程。平时之所以会碰到三套管理入口，是因为组件从哪来、由谁维护、何时加载，各不相同。

| 组件放在哪里 | 装进来以后负责什么 | 平时怎么管 |
|---|---|---|
| 主仓库的 `packages/` | Agent 循环、Skills 调度、MCP 管理、本地文件操作和子代理编排 | 随主程序提供，按 profile 覆盖参数 |
| 主仓库的 `packages/connector/` | 把外部协作应用接成可调用的工具 | 按需启用，再从对应入口给账号授权 |
| 外部 JSON 索引指向的包 | 增补模型路由、诊断、后台执行等能力 | 自己选索引、核对来源并管理插件版本 |

这里最容易误判的是「发现」页。dsh 不随安装包分发外部索引，所以新环境里页面为空是预期行为。想用界面装社区扩展，可在「设置 → 插件 → 实验性插件」打开「自定义插件索引」，然后到「发现」页点「添加索引源」，填入可信社区提供的 JSON 索引 URL，例如 `dsh-plugin-hub` 仓库给出的地址。搜索并选定插件时，核对确认窗口里的 npm 包名与版本，或 Git Commit 哈希；装完以后重启对应的 Web profile。索引通过格式检查，只代表它能被读取，包本身仍需按来源和权限判断。

部署脚本里可以直接指定 profile。下面一条演示从 npm 安装固定版本，另一条演示从 GitHub 分支取包；根据来源选用，然后重启。`#main` 跟随分支变化，多套环境需要一致时，固定版本更容易对账。

```bash
# 从 npm 安装指定版本
dsh plugin --profile web add "dsh-plugin-name@1.0.0"

# 从 GitHub 的 main 分支安装
dsh plugin --profile web add "github:owner/repo#main"

# 重启 Web profile，加载插件
dsh --profile web
```

已经随应用启动的核心组件走另一条路。通过 `npx @deepseek-ai/dsh web` 启动时，基础包会自动加载，也无需按社区插件的方式装卸。碰到默认策略不合适的情况，改 `$DSH_HOME/profiles/web/cordis.patch.yml` 对应条目即可。若装完扩展却看不到工具，先对照安装目标和实际运行的 profile，再检查重启后的加载情况。

## 同样是办公连接器，出错要去两处查

官方维护的七个 Connector 可以先按工具请求的落点来分。飞书、钉钉、腾讯会议和企业微信依赖本机 CLI，运行时按可执行文件的绝对路径调起命令，环境和账号状态都跟执行节点有关。腾讯文档、Linear、Notion 走 MCP 与 OAuth：工具在 MCP 服务侧暴露，账号到插件页完成授权。这一组更适合把工具执行环境和账号授权分开管理。

| Connector | 工具是怎么接进来的 | 去哪里授权 | 适合交给它的活 |
|---|---|---|---|
| 腾讯文档（Tencent Docs） | 注册 MCP Server，配合 OAuth | 插件页 | 找在线文档、读正文、编辑内容 |
| Linear | 托管 MCP Server，配合 OAuth | 插件页 | 跟踪研发 Issue、更新任务状态 |
| Notion | 托管 MCP Server，配合 OAuth | 插件页 | 查询知识库，读写页面和 Database |
| 飞书（Feishu） | 官方 `lark-cli` 配合内置 Skill | CLI 账号页 | 操作云文档、收发群消息 |
| 钉钉（DingTalk） | 固定版本的官方 `dws` 及内置 Skill | CLI 账号页 | 调用工作台能力、发起流程 |
| 腾讯会议（Tencent Meeting） | 官方 `tmeet` 加 Skills 注册 | CLI 账号页 | 建会、查会、管理会议信息 |
| 企业微信（WeCom） | 官方 `wecom-cli` 搭配内置 Skill | 命令行 | 推送内部消息、接入工作台应用 |

同样是「工具能看到，调用却失败」，排查顺序也不一样。CLI 这边先看运行 dsh 的那台机器能否执行命令、对应账号是否已经授权；MCP 这边先查服务连接、OAuth 状态，以及授权账号能否访问目标资源。最省事的验收做法是各选一个读操作：能查会议或取回文档后，再验证创建会议、发消息这类写操作。

国内协作团队可以从已有的飞书、企微或腾讯文档空间入手；研发排期放在 Linear、知识集中在 Notion 的团队，就从对应连接器开始试。官方连接器跟随主仓库迭代，核对兼容性时可以从同一个发布记录查起。社区插件有自己的发布节奏，升级 dsh 前得同时看它们的 Changelog。

## 插件从手头的麻烦挑，别从榜单往下装

仓库与社区的体量可以作为找扩展的线索。以 2027 年 1 月为统计口径，`deepseek-ai/deepseek-harness` 的数字为 29 万 GitHub Stars；`awesome-deepseek-harness` 汇总的规模是 500 多款插件、300 项技能，范围横跨二十多个细分方向。这些是所引口径下的数字，不代表实时统计。检索时可以从 `dsh-external/hub` 与 GitHub 的 `dsh-plugin` 话题起步。真正值得装进日常环境的，通常只有眼下能解决问题的那几个。

**推理成本高，就先把规划与动手分开。** `dsh-plan-execute`（dsh-external）给 Planner 和 Executor 分别绑定模型。前者用推理能力较强的模型切分任务、明确依赖与交付条件，后者可用 DeepSeek V4.1 Flash 处理代码生成、文件读写和高频工具调用。两个模型可以来自一个聚合接口，也可以各走一家官方 Provider。节省多少取决于规划往返、执行重试和输入输出长度，适合拿同一任务对照累计 Token，再决定怎样分配。

**挂上 MCP 以后上下文很快吃紧，先看谁占了窗口。** `dsh-context`（bowenliang123）把系统指令、技能目录、工具 Schema 的 Token 占用摊在 Web 侧栏，还会标出压缩发生的时点。如果会话没聊几轮就开始压缩，先把这张分布图和已启用的工具对照，往往比反复删聊天消息更容易找到原因。

**会话里有慢活，拆给后台；有固定时刻的活，交给调度。** `dsh-background-agents`（PerryLink）用官方子代理接口做异步执行。可以从当前会话派发任务，再在侧栏看进度、补指令或停止；子代理可单独约束工具权限和嵌套层数。`dsh-tasks`（weibaohui）处理的是另一类问题：用标准 Cron 表达式唤起会话，绑定本地工作区，支持手动试跑和自动归档，适合定时汇总资讯或巡检日志。

**交付容易跳过验收，就把研发过程装进工作流。** `dsh-gsd-bundle`（jaaty）在 Cordis 中引入 Git Ship Done，让任务依次经过 `spec → discuss → plan → execute → verify → ship`。需求和方案先形成记录，再拆解、编码、验证和交付。一次端到端功能开发跨了多个会话时，这条流程能提供明确的检查点。

**缺少外部资料入口，可先试多引擎搜索。** `dsh-free-web-search`（delef）支持 Bing、DuckDuckGo、SearXNG，并在搜索源不可用时按回退链切换，也可接 Exa、Tavily。它提供时间筛选、GitHub 或 Reddit 定向检索和本地 LRU 缓存；用内置免费路线时不必先配置 API Key。

**工具能换，已经积累的工作资料也要带上。** `dsh-claude-move`（PerryLink）面向来自 Codex、OpenCode、Hermes 等 Coding Agent 的迁移，导入范围包括历史会话、记忆、自定义指令与斜杠命令。审批环节可以控制导入动作，幂等校验用于减少重复执行带来的冲突。切换日常环境前，可先挑一组有代表性的资产，核对导入后是否还能正常使用。

我会把第一次验收留给一个足够小的任务：选定一个已实测的模型，让它通过一个完成授权的 Connector 读一条数据，然后在同一个 profile 里重复这条链路。这个基线在手，后面再加双模型规划、后台子代理或 Cron，都能看清是哪一段改变了成本和稳定性。插件多了以后，最有用的线索往往还是那次最简单的成功调用。

查阅入口：[DeepSeek Harness 官方仓库](https://github.com/deepseek-ai/deepseek-harness) · [Token173 接入地址](https://token173.net/v1)
