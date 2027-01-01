> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness排障：从启动到模型接入

> **摘要**：DeepSeek Harness 出现白屏、闪退或截图推理失败时，先按故障发生的位置缩小范围。本文对比桌面端与 Web UI 的排查路径，梳理 React 19 升级、Profile 迁移和系统授权的检查顺序，并给出官方 API 与兼容网关的配置及验收方法。

> **标签**：DeepSeek Harness / Agent / 故障排查 / 模型API / MCP

---

DeepSeek Harness（`dsh`）出了问题，先确认失败发生在哪一步：进程能不能启动、页面能不能打开、电脑操作能不能拿到截图、模型能不能接收这张图。四个环节各有一套检查方法。比如 `ERR_MODULE_NOT_FOUND` 应从启动配置下手，而界面正常却报 `MISSING_CREDENTIAL`，要查的是模型凭据。先把故障分层，通常比重装桌面端或重置整个 Profile 更快。

## 按症状选检查入口

| 看到的现象 | 优先检查 | 如何验证 |
| --- | --- | --- |
| 启动即退出，日志有 `ERR_MODULE_NOT_FOUND` | 对应 Profile 的 `cordis.patch.yml` 是否引用了找不到的模块 | 移除或修正出错条目后，进程能否继续启动 |
| 服务起来了，页面却白屏或少了部分组件 | Node.js 版本、React 19 与社区 UI 插件的兼容性 | 暂停第三方 UI 插件后，基础页面能否渲染 |
| 升级后找不到电脑操作，或者旧 Profile 一加载就闪退 | 内置开关的位置、旧 `agents` 字段及当前版本 | 切换到已修复的版本后，能否在内置插件列表看到入口 |
| 开关打开了，应用仍无法操控 | macOS 授权、Windows helper 签名及目标窗口的权限级别 | 能否在已解锁的桌面里访问普通应用并取得截图 |
| 截图后报错，或请求提示 `MISSING_CREDENTIAL` | Key 是否加载、Model ID 是否正确、模型是否接受图片 | 先验证模型接口，再发一次带截图的请求 |

如果前两行就没通过，先不用改 API 配置；如果排到了最后一行，也没有必要先动系统权限。每轮只改一个变量，才能从结果判断是哪一层出了问题。

## 先恢复基础界面，再处理升级兼容

**启动日志优先于界面设置。** 插件配置里一条已经失效的引用，就可能让运行时在 UI 出现前退出。此时从磁盘上找对应的配置：数据根目录默认是 `~/.dsh`，Windows 下为 `%USERPROFILE%\.dsh`；如果进程设置过 `DSH_HOME`，应以该路径为准。Web UI 对应 `profiles/web/cordis.patch.yml`，桌面端对应 `profiles/desktop/cordis.patch.yml`。先备份，再依据日志里的包名暂时注释相关条目，或者恢复上一份能用的配置。只改发生故障的 Profile，便于重启后验证。

**本地 Web UI 先过 Node.js 这一关。** `v0.3.0` 系列要求 `^24.22.3 || >=26.13.1`。终端里装了多套 Node.js 时，应该在实际执行 `npx` 的会话中查版本：

```bash
node --version
npx @deepseek-ai/dsh web
```

默认访问地址是 `http://127.0.0.1:3080`。如果运行环境达标，进程也能启动，但升级后社区插件挂不上去，可以先停用近期安装的 UI 插件，再逐个启用复测。该系列前端已迁移到 React 19，基础页面能开、某个插件一启用就白屏，通常更值得查插件适配。恢复使用前，确认插件维护者已发布兼容版本。

旧 Profile 还要单独看 `agents` 字段：废弃配置可能在启动时引发崩溃。版本记录中，2027 年 1 月 14 日的 `dsh-v0.3.0-rc.2` 修复了这一兼容问题，1 月 16 日跟进的 `dsh-v0.3.0-rc.3` 也包含修复。桌面端和 Web UI 若表现不同，先核对两者实际启动的版本及各自的 Profile。

## 电脑操作开关打开后，怎么验收

从 `dsh-v0.3.0-rc.2` 开始，原先单独安装的 `@deepseek-ai/dsh-cua-bundle` 已退出配置流程。现在要从侧栏进入「插件」，在「内置插件配置」里找到「自动电脑操作」。开关落在当前 Profile 的 `ui-cua.enabled`：`rc.2` 默认关闭，`rc.3` 改为默认开启，同时加入虚拟指针预览，并处理了 Windows 按键释放和临时 UWP 窗口识别的问题。查开关时先确认当前用的是哪个 Profile。

如果要从外部工具调用，先在桌面端应用菜单里点「管理 dsh 命令…」注册 CLI，再运行下面的命令，确认终端找到的是 `0.3.0-rc.2` 或更新版本：

```bash
dsh --version
```

按 2027 年 1 月的支持范围，电脑操作适用于 macOS 14 及以上和 Windows 11 x64，WSL 不在支持列表。接下来的检查取决于操作系统。

| 平台 | 先看哪里 | 优先处理方式 |
| --- | --- | --- |
| macOS | 辅助功能、屏幕录制是否都授权给正在运行的 helper | 从插件详情的「系统权限」逐项申请，随后在系统设置中确认已允许 |
| Windows | 智能应用控制是否拦了自行构建的 helper | 复用桌面安装包自带的签名程序，并在当前 Profile 固定其路径 |

macOS 上，`rc.2` 已为 npm 分发的辅助程序签名，可减少升级后授权反复失效的情况。发行版 helper 为 `DSH Computer Use.app`，从源码构建的则是 `DSH Computer Use Dev.app`。两个名字对应不同的构建产物，授权时别选错。如果系统设置里找不到对应项，可以把实际运行的 helper 拖入列表。确认「辅助功能」与「屏幕录制」均显示已允许，再重试同一操作。

Windows 上，智能应用控制（Smart App Control）可能阻止未签名的本地编译产物。可选方案包括用受信任的证书给程序签名、调整智能应用控制设置，或直接复用桌面发行包的签名文件。第三种保留了现有系统防护，也省去了证书管理。把下面的配置并入当前 Profile 的 `cordis.patch.yml`，将 `helperPath` 改成实际安装目录中 `resources\app.asar.unpacked` 下对应文件的绝对路径，然后重启：

```yaml
- id: cua-windows
  config:
    helperPath: 'C:\DSH\resources\app.asar.unpacked\dsh\node_modules\@deepseek-ai\dsh-cua-windows\native\bin\win-x64\dsh-cua-windows.exe'
```

如果普通窗口能操作、以管理员身份运行的软件却不行，检查 DSH 桌面端是否也以管理员身份启动。验收时先选已解锁会话下的普通窗口；锁屏和 UAC 弹窗期间，系统都会阻断自动化输入。

## 直连还是网关：按维护成本选接口

插件能启动、helper 能截图之后，再检查模型端。单一模型优先考虑直连；多个 Agent 需要在不同模型间切换时，可以把统一入口作为备选。选型时应分别确认模型能力和协议兼容，两者不能互相替代。

| 接入方式 | 更适合 | 配置时要确认 |
| --- | --- | --- |
| DeepSeek 官方 API | 个人开发、长期固定使用一家模型供应商 | 官方 Key 是否保存、`deepseek-flash` 对应的模型快照是否满足任务需求 |
| Token173 兼容网关 | 多家模型共用接入层，团队想集中维护端点和凭据 | Model ID 是否在平台可用、图像输入能否透传、请求参数是否兼容 |

聚合接入可以把多套 Base URL 和 Key 的维护集中起来，换模型时也更少改应用配置；按量结算则便于跟踪实际 Token 开销。相应地，路由是否适合生产使用，要以所选模型和真实请求的验证结果为准。Harness 自身采用 MIT 协议，桌面端、CLI 与 `cua-mcp` 模板可免费使用；接入模型后，调用费用按所选 API 计费。

### 直连：先核对凭据，再确认模型路由

在桌面端或 Web UI 打开「设置」里的「模型」，选内置的 **DeepSeek API** 卡片，保存从官方平台获取的 Key。凭据字段是只写的，保存后看不到明文属于正常行为。官方端点是 `https://api.deepseek.com`，模型 ID 使用 `deepseek-flash`。按 2027 年 1 月 14 日的版本信息，该 ID 指向 `DeepSeek-V4.1-Flash-1214`。这个快照基于英伟达与昇腾 950DT 联合训练，具备原生图像理解，并针对桌面操控做了强化；没有进行 CUA 专项优化的旧快照不宜用于复杂桌面任务。

通过终端管理密钥时，默认凭据文件是 `~/.dsh/.credentials.yaml`。它应使用扁平的键值映射，别额外套顶层节点，也别给密钥留空。Harness 会拒绝加载其他用户可读的凭据文件。在 POSIX 系统上，创建文件后可执行：

```bash
chmod 700 ~/.dsh && chmod 600 ~/.dsh/.credentials.yaml
```

如果设置了自定义 `DSH_HOME`，检查实际目录中的文件。环境变量在进程启动时读取，因此在终端更新 Key 后，要从带有新变量的环境重新启动 `dsh`。

### 网关：用一次配置验证三项能力

在「设置」→「模型」→「添加模型提供商」打开「自定义模型 API」，将协议设为 `OpenAI Chat Completions`，地址填写 `https://token173.net/v1`，再录入平台 Key 与已核对的 Model ID。在模型选项里打开「图片」输入；只保留默认的「文本」时，窗口截图无法作为模型输入提交。界面保存后，通常可以在下一次请求中验证配置。

偏好用 YAML 管理配置时，可以编辑 `$DSH_HOME/profiles/web/cordis.patch.yml`。如果已经有 `llm-pi-ai`，把 `gateway` 合并进原有 `providers`，保留其它 Provider 的字段。`deepseek-flash` 在这里是配置示例，实际使用时以网关列出的 ID 为准：

```yaml
- id: llm-pi-ai
  config:
    providers:
      gateway:
        apiKeyEnv: GATEWAY_API_KEY
        api: openai-completions
        baseURL: https://token173.net/v1
        models:
          - id: deepseek-flash
            input: [text, image]
```

先在已经设置了 `GATEWAY_API_KEY` 的终端中请求模型列表，验证这条路径的网络、鉴权和模型名：

```bash
curl -fsS 'https://token173.net/v1/models' \
  -H "Authorization: Bearer $GATEWAY_API_KEY"
```

列表能返回只说明基础请求能通。接下来分别跑一次纯文本和一次带图请求，按差异定位问题：

- **列表失败或 Harness 报 `MISSING_CREDENTIAL`**：核对 URL 和 Key，并检查 `apiKeyEnv` 与启动环境或 `.credentials.yaml` 里的键名是否逐字一致。文件模式应为 `600`。终端里的 `curl` 能通，也不能证明已经启动的桌面进程拿到了同一份环境变量。
- **文本能跑，截图请求失败**：检查界面是否启用了「图片」，或 YAML 是否声明 `input: [text, image]`；再确认所选模型及接口确实能处理图像。
- **请求打到错误路径**：`api: openai-completions` 的 Base URL 通常保留 `/v1`；如果改用 `api: anthropic-messages`，Base URL 不附加该后缀，由 Harness 拼出 `/v1/messages`。
- **接口拒绝特定字段**：根据网关报错按模型配置兼容项。可用 `compat.maxTokensField: max_tokens` 调整 Token 上限字段；`compat.supportsDeveloperRole` 根据接口是否接受 `developer` 角色设为 `false` 或 `true`；思考参数需要 DeepSeek 格式时，再配置 `compat.thinkingFormat: deepseek`。逐项调试比同时打开所有兼容项更容易找到原因。

## 外部工具单独验收 MCP

在 Claude Code、Codex、Cursor 或 VS Code 中接入桌面操控时，把 `@deepseek-ai/dsh-cua-mcp` 放在专用的 `cua-mcp` Profile。常规 Web Profile 通常已经包含 `dsh-base`，把两者堆在同一个 Profile 会引入冲突。MCP 客户端应通过 stdio 启动服务：

```bash
dsh --profile cua-mcp
```

这个模式提供 `cua_get_api_reference`、`cua_run_code` 和 `cua_reset` 三个工具。若服务启动后日志读写异常，再检查 `DSH_HOME` 是否误用了 Web 或桌面端的数据目录。`cua-mcp` 在 `sessions` 中使用 zstd 压缩日志，共用目录的另一份 Profile 如果配置了 `compression: none`，就可能发生读写冲突。给 MCP 服务指定独立的数据根目录，能直接隔离这类问题。

如果只有 `claude -p` 之类的无交互调用失败，检查授权方式。`DSH_CUA_CONSENT` 默认是 `elicit`，访问应用需要弹窗确认；无交互会话无法完成确认，请求会被拒绝。确有无人值守需求时，再对该服务显式设置 `DSH_CUA_CONSENT=allow`，并保留 `DSH_PERMISSION_MODE` 的默认值 `workspace-write` 来限制写入范围。

修复后，建议把验收分成三个可复测的动作：打开对应 Profile 的界面、在普通应用窗口拿到截图、让选定模型理解这张图。需要从外部工具接入时，再单独检查 MCP 的工具列表与一次交互调用。哪一步重新失败，就回到该层检查；这套顺序在下一次升级或切换 API 时也能直接复用。
