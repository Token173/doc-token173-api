> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness：从接入模型到定位故障

> **摘要**：页面能打开，模型却发不出请求；主对话已经通了，Codex 委派仍然失败。本文从这些常见现象出发，带你核对实际运行的 dsh、选择模型接入协议，并用端口对照、纯文本新会话和诊断日志，把 Host、插件、网络及会话故障逐一定位。

> **标签**：DeepSeek / 智能体框架 / Node.js / API接入 / 故障排查

---

DeepSeek Harness 的页面已经打开，模型也填进了设置，怎么发一句“你好”还会报 `fetch failed`？如果浏览器又恰好能打开服务商文档，很容易误以为是 Key 填错了。此时更有用的线索是：页面由浏览器访问，对话请求却由 Node.js Host 发出。两者各走各的网络路径，成功的那一步只证明了它自己的链路可用。

DeepSeek Harness（`dsh`）是 DeepSeek 开源的智能体运行框架，借助 Cordis 的依赖注入组织插件。这个设计让插件可以复用上游服务，也让一个必需插件的初始化错误表现为多个下游模块没有动静。因此，排查时先问“哪一步已经成功”，再看紧接着失败的那一步。页面打不开，就从运行入口和监听端口查起；能聊天却无法委派，就直接查子代理；只有历史会话出问题，则先保留会话文件。每轮复验只动一个条件，才能知道是哪项改动影响了结果。

## 页面已经打开，怎么把模型请求跑通？

Web 和 Desktop 都可以从 **设置 → 模型 → 自定义设置** 添加服务，也可以通过 Profile Patch 写入配置。联调时先只配一个模型，把协议、Base URL、Key 和模型 ID 逐项确认。接着新建空白会话，发一条简短的纯文本消息。这次测试刻意不带图片、工具纪录和长上下文，成功后再把实际业务的输入加回来。

### 两种接法，关键都在协议匹配

| 接入方式 | 怎么填写 | 联调时重点看什么 |
| --- | --- | --- |
| 直连服务商 | 按目标端点选择 `openai-completions`、`openai-responses` 或 `anthropic-messages`。DeepSeek 和 OpenAI 的基础地址示例分别为 `https://api.deepseek.com/v1` 和 `https://api.openai.com/v1`。 | 用官方控制台签发的 Key，或让 Host 读取相应的环境变量；模型 ID 以服务商给出的值为准。若需要代理，从 Host 的网络环境查起。 |
| 经聚合网关接入 | 如果使用 Token173 的 OpenAI 兼容接入方式，协议选 `openai-completions`，Base URL 填 `https://token173.net/v1`，再配置网关签发的 Key。 | 从平台目录确认模型 ID，核对该 Key 的授权范围。网关若提供请求日志，可以用时间戳、状态码和 Request ID 与本地日志对照。 |

Base URL 填的是客户端组装请求的起点。使用 `openai-completions` 时，不要把完整的 `/chat/completions` 路径再填进去，否则组装后的请求可能打到错误路径。模型名也要用 API 接受的 ID：界面展示名称适合给人看，不一定能直接作为请求参数。

需要在同一套 Agent 工作流里调度 Claude、GPT、Google 或 DeepSeek 系列时，聚合入口的价值在于减少需要单独维护的 Base URL 和凭证配置。如果 Host 能直达网关，也不必为这一条请求另外配置出站代理。对支持子 Key 的平台，可以给不同任务分配各自的模型范围与额度；具体能用哪些模型、兼容哪些字段，仍要以平台实际返回和当前授权为准。

### 列表为空、鉴权失败和参数错误怎么区分？

- **`MISSING_CREDENTIAL`**：先确认保存的是当前 Provider 的凭证。若配置引用环境变量，检查启动这个 Host 的进程能否拿到变量；另开一个终端后能读到，并不能证明已经运行的进程也读到了。
- **`UNKNOWN_MODEL`**：检查当前会话实际选中了哪个模型，以及该 ID 是否已在客户端登记。若本地配置存在，再核对服务端接受的拼写。
- **`GET /models` 返回 `401` 或列表为空**：`401` 值得核查 Key 和授权。空列表还可能是服务端未开放模型发现接口，或返回结构无法识别。可以手填准确的模型 ID，用一次 `/chat/completions` 请求检验推理接口。目录里能看到模型同样不代表当前 Key 可以调用；套餐范围、并发限制和额度都可能影响结果。
- **对话请求反复返回 `400 Bad Request`**：查看响应体点名了哪个字段。如果问题集中在 `developer` 角色或 `max_completion_tokens`，再对目标 Provider 开启相应的兼容选项。地址、模型和凭证字段要与修改一起保留，因为 Patch 会替换整条插件配置。

```json
{
  "compat": {
    "supportsDeveloperRole": false,
    "maxTokensField": "max_tokens"
  }
}
```

这段 JSON 是 Provider 配置中的兼容片段，不是一份完整配置。若服务端只拒绝其中一项，可以仅修改对应开关，并用同一条纯文本消息重试。直接换服务商、换 Key、换模型再一起切开关，即使恢复了，也很难判断实际触发点。

## 浏览器能访问，为什么 Host 仍提示 `fetch failed`？

打开接口文档只能确认浏览器能访问那个地址。`dsh` 启动时从环境读取 `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY` 和 `NO_PROXY`，不会自动套用操作系统图形界面的代理选项。要让 Host 拿到代理变量，可以在启动它的 Shell 中设置，或写入 `$DSH_HOME/.env`；把 `.env` 放进当前项目目录并不能完成这一步。修改后要重启真正发请求的 Host。

在启动终端执行下面的命令，可以确认 Shell 有没有这些变量，同时避免输出代理用户名和密码：

```bash
node -e 'for (const k of ["HTTP_PROXY","HTTPS_PROXY","ALL_PROXY","NO_PROXY","NODE_EXTRA_CA_CERTS"]) console.log(k + ": " + (process.env[k] ? "set" : "unset"))'
```

`set` 只说明这个 Shell 里的变量非空，不能验证代理地址有效，也不会反映 Desktop 独立进程或 `$DSH_HOME/.env` 的内容。`0.2.2-rc.1` 不支持 SOCKS 代理，本机回环流量默认直接连接。若所在企业网络会审计 TLS，按组织要求在启动前将 `NODE_EXTRA_CA_CERTS` 指向发放的 `.pem` 或 `.crt` 根证书文件。重启后重复同一个请求，保留底层错误，以便判断问题是否仍在网络或证书阶段。

## 连页面都进不去，终端实际启动了哪套 dsh？

这个问题通常比“有没有装最新版”更有用。一台机器可能同时有 npm 安装版、源码构建和 Desktop，命令行查到的版本未必就是刚才失败的进程。这里采用的版本基线是 2027 年 1 月 10 日的 npm 快照：`@deepseek-ai/dsh` 的 `latest` 和 `next` 均指向开发者预览版 `0.2.2-rc.1`，该包的 `engines.node` 要求 `>=24.9.0`。标签会变动，实际操作时用查询结果确认；不要用早期围绕 `import.meta.main` 的教程推断这个版本能跑在更低版本的 Node.js 上。

```bash
node --version
npm --version
npm view @deepseek-ai/dsh dist-tags --json
npm view @deepseek-ai/dsh@0.2.2-rc.1 version engines --json
dsh --version
```

通过 `npx` 临时运行时，没有全局 `dsh` 命令很正常。若原本预期调用已安装的 CLI，命令一执行就退出或没有日志，可以用 `which dsh` 看入口是否被旧安装抢占。npm 版的实际来源可能是全局安装、项目本地依赖或 `npx` 缓存，记录启动方式比只记一个版本号更有用。

源码构建要核对仓库 Tag 与产物是否对应。这里的固定 Tag 声明使用 `pnpm@11.28.5`，命令如下：

```bash
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm dsh web` 只负责启动。更新代码后如果界面还是旧的，应该重新执行 `pnpm run build`，单独重启会继续用已有产物。Desktop 则自带运行时，升级全局 npm 包不会改动桌面内核。核对 Desktop 时记下客户端版本，再通过菜单里的 **管理 dsh 命令…** 查看内置 CLI 路径。

### 卡在下载、编译，还是端口绑定？

如果安装尚未结束，下面的检查只针对 npm 链路；即使全部通过，也无法说明模型 API 可达。

```bash
npm config get registry
npm ping
npm view @deepseek-ai/dsh@0.2.2-rc.1 version
```

连接超时或 TLS 报错时，沿当前 Registry 查镜像源、防火墙和证书。如果出现 `gyp ERR!`，应从堆栈里提取失败的原生子依赖及版本，然后针对那个依赖找编译原因。清空全局缓存会改动更多条件，也无法解决已经明确的编译问题。

安装成功后，Web 默认绑定 `127.0.0.1:3080`；Desktop 的实际端口由系统动态分配。SSH 启动或传入 `--no-open` 时，没有自动弹浏览器并不代表启动失败，试着访问终端给出的完整 URL，其中可能带有认证参数。遇到 `EADDRINUSE`，用同一个版本切换端口：

```bash
npx @deepseek-ai/dsh@0.2.2-rc.1 web --port 8080 --no-open
```

如果 `8080` 可以启动，再找出占用 `3080` 的具体进程；确认是不用的旧实例后，让它正常退出即可。批量强杀 Node 进程可能影响同机的其他服务。这个版本的 CLI 不接受 `--host 0.0.0.0`，用它处理访问失败会在参数检查阶段就被拒绝。

## Host 拉不起或插件无效，该去哪里找证据？

Host 崩溃时，终端尾部的一句报错常常只是汇总。沿 `Full diagnostics:` 给出的路径查看报告，找到最先失败的模块、原始调用栈，以及正在等待服务的插件。`0.2.2-rc.1` 的必需插件启动失败后，报告会落到 `$DSH_HOME/logs/startup-<timestamp>-<uuid>.log`，默认日志目录是 `~/.dsh/logs/`。可选插件出错未必生成这份启动报告，可以转查对应 Profile 的插件日志。

### 看到 bundle 解析失败，先找地址再装包

`cannot resolve profile bundle` 的关键在于包应该从哪儿解析：随产品内置的组合包从当前 `dsh` 的安装目录找；给 Profile 另行添加的扩展，从该 Profile 的依赖目录找。只有确认 `web` Profile 丢失了外部依赖、而清单还在，才适合备份 Profile 后按清单重装：

```bash
pnpm --version
dsh plugin --profile web install
```

如果团队已经决定弃用那个包，应使用面向该包名的 `remove` 操作，让清单与实际依赖同步。仅删除目录会留下仍需加载该包的配置，下次启动还会尝试解析。

### 改完配置却没变化，检查哪一层赢了

针对同一个 Profile 查看默认值和合成结果，再在本机做差异比对：

```bash
dsh --profile web --dump-default-config
dsh --profile web --dump-config
```

配置从组合包默认值开始，依次应用 Profile Patch、Home Patch、CLI Patch，后到的层级优先。若两层改的是同一插件行，后一层会替换该行整个 `config` 对象。比如只在后层写兼容开关，先前配置的模型、地址和 Key 都可能随旧对象被替掉。新建 Profile 也会继续受到全局 Home Patch 的影响，不能直接用创建新 Profile 来排除它。

运行 `--dump-*` 有可能创建尚未初始化的 Profile，输出也可能带明文凭证。比较结果留在本地；若要贴进工单，先删敏感值。`--from-default-profile` 会将默认模板覆盖到目标 Profile，原有依赖和自定义 Patch 都可能被替换，使用前按重置来评估。

### 勾上了还不能用，卡在哪个状态？

插件文件下载好了、用户保存了启用意图、Host 完成激活、前端同步成功，是四次不同的状态变化。`plugin-manager` 的 `enabled` 只能证明启用设置已保存。Web 中要变更插件，到侧栏的 **插件** 面板；**设置** 里的插件列表用于查看。

| 信号 | 怎么理解 | 去哪儿确认 |
| --- | --- | --- |
| `restart-required`，且 `restartReason: no-hmr` | 该变更不能走热更新。 | 改动保存后，重启正在承载此 Profile 的运行时，再看状态。 |
| `unsupported-platform` | Host 所在系统或 CPU 架构不在插件支持范围。 | 查看运行进程的宿主机器。浏览器所在设备的型号没有诊断价值。 |
| `application: 'failed'` | 激活代码或服务依赖解析失败。 | 读 Profile 下的 `.plugin-manager/logs`。包和启用意图可能仍保留，不能假定失败会完整回滚。 |
| 仅页面提示同步出错 | 客户端读取状态或渲染出了问题。 | 从浏览器开发者工具获取错误，再和 Host 的激活结果比对。 |

默认 Web Profile 的插件日志在 `~/.dsh/profiles/web/.plugin-manager/logs/`。维护 Desktop 时要完全退出应用，关掉一个窗口可能还留着后台 Host。退出后用桌面自带的 CLI 操作 `desktop` Profile，全局 npm CLI 无法接手这个内置 Profile。出现致命崩溃时，可以用恢复弹窗导出 `crash-*`；执行原生恢复会停用第三方包、备份 Profile Patch 并重启，但会保留全局 Home Patch。若恢复后仍复现，那个覆盖层仍值得检查。

## 聊天正常后，为什么 Codex 委派还是失败？

一条主模型回复只证明主对话链路通了。`subagent_codex` 有自己的运行时沙箱和身份验证边界。工具都没出现时，去看 Codex 组合包是否实际激活、Host 是否完成了要求的重启，以及 Config Patch 是否禁用了该工具行，或同名 Preset 是否造成覆盖。这个版本会在组合包激活后自动注入 `subagent_codex`，不需要按旧教程再复制一份 Preset。

能选工具、但首次委派就卡在 `initialize`，则应核查 Locked Payload。Codex 包使用与操作系统和架构绑定的二进制载荷；平台不受支持、安装损坏或省略 `optional dependencies` 都可能在初始化时暴露。系统全局的 `codex` 命令即使运行正常，也不能替代这项检查，因为插件不会自动回退到全局 CLI。

`product-error` 要配合 Host 原始日志看：失败发生在 Initialize、Transport、Execution 还是 Validation？这个阶段信息比一上来改模型网址更有用。还要考虑任务有没有依赖上一次委派留下的上下文：每次发起 Codex 委派都会创建新的 Ephemeral Thread，不能用原生长会话的方式跨次续接。

## 新会话没事，旧会话打不开或续聊失败怎么办？

先备份旧会话文件。旧记录如果无法打开，可以按异常类型选择操作，无须手改日志结构来尝试“降级”。

| 异常 | 对应的检查 |
| --- | --- |
| `SessionFormatUnsupportedError` | 对照写入这份会话的版本和正在读取它的版本；Schema 不兼容本身不等于文件损坏。 |
| `SessionPersistenceCorruptionError` | 排查存储截断或内容解析失败，保留故障文件，并从备份或日志寻找恢复依据。 |
| `SessionAlreadyOwnedError` | 查看有没有后台 Web 或 Desktop 实例正持有写锁，让对应进程正常退出。避免并行写入或直接删除 Lockfile。 |

如果旧会话可以打开，到发送新消息才出错，把注意力放在请求载荷上。切换模型后，历史图片和特殊工具调用记录仍可能被带进下一次请求。新模型要是不能接收这些内容，改本地的能力声明也不会删掉历史数据。另起纯文本会话做对照，可以把会话持久化、历史载荷和模型接口这几类问题区分开来。

## 给维护者的报告，怎样写到拿来就能复测？

准备在官方 GitHub Discussions 反馈时，与其罗列重装、换 Key 和清目录的过程，不如记录失败那一刻的入口、配置范围和最小触发动作。下面这份清单可以直接填：

```text
1. 启动形态：npm Web、源码构建或 Desktop
2. 版本记录：dsh、Node.js，以及适用时的桌面客户端版本
3. 运行位置：宿主操作系统、CPU 架构和实际 Profile
4. 触发方法：从启动开始的 CLI 命令或界面操作路径
5. 失败证据：首个根因、异常模块，或 HTTP 状态码与响应体
6. 单项对照：只换端口、只停用第三方插件或只改用纯文本新会话的结果
7. 日志索引：相关 startup-*.log 或 .plugin-manager/logs 片段、时间戳和网关 Request ID
```

提交前把计划公开的日志从头检查一遍。启动诊断和插件异常栈不会自动遮蔽所有敏感值，尤其留意 API Key、代理账号密码和本地访问链接中的认证 Token。删掉这些值，保留状态码、调用栈和必要的请求标识，维护者仍能对照故障发生的阶段。

可对照 [DeepSeek Harness 官方中文 README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.1/README.zh.md) 核验版本行为；聚合接入使用的 API 根地址为 `https://token173.net/v1`。下次遇到故障，先用一句话写下已经通过的测试，再写下失败的最小动作。比如“新会话纯文本能返回，旧会话续聊失败”，这两条结果比一张通用错误截图更能指明下一步：保留历史记录，查具体载荷，而不是把整个环境重新装一遍。
