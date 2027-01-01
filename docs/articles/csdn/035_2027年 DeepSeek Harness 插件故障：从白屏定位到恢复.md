> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 DeepSeek Harness 插件故障：从白屏定位到恢复

> **摘要**：给 DeepSeek Harness 加装扩展后，窗口一闪就关，或者服务还在运行、网页却只剩背景，该从哪里查起？这份教程按进程、插件配置和界面三层拆解故障，演示如何用 CLI 隔离问题、保留会话与密钥，并在恢复后验证模型 API。

> **标签**：DeepSeek Harness / Agent / 故障排查 / 前端 / 模型API

---

装完一个扩展，DeepSeek Harness 的窗口还能弹出来，但侧边栏空了，网络面板又全是 404。此时该卸载刚装的插件，还是重启应用？判断依据不在白屏本身，而在**宿主是否还在运行，以及界面能否重新从宿主拿到数据**。服务正常时，强制刷新就可能恢复；如果宿主在读配置或加载插件时已经退出，刷新再多次也没用。

DeepSeek AI 开源的 DeepSeek Harness 提供 `dsh` 命令行。它以 Cordis 为底座，由 Profile 决定当前加载的一组插件，Bundle 则把相关能力打包交付。桌面界面、Web UI、模型路由和工具都能通过这套机制接入。Electron 桌面端和 `dsh web` 使用同一个本地数据根目录，但各自的渲染与退出流程不同。于是，同一个插件故障可能让两端同时出问题，也可能只影响某个窗口或标签页。

## 先留住现场，再选排查入口

未设置 `$DSH_HOME` 时，数据根目录是 `~/.dsh`，Windows 上对应 `C:\Users\<用户名>\.dsh`。Profile 的配置及依赖可以到 `$DSH_HOME/profiles/<profile-name>/` 找；覆写和禁用设置写在 `cordis.patch.yml`，模型凭据则在根目录的 `.credentials.yaml`。动配置之前，备份出问题的 Profile。若已考虑重装，再确认会话数据和凭据也有副本。

排障时把时间、入口和报错放在一起看：是刚更新应用，还是刚启用某个包？网页能访问，还是端口根本没有起来？记录正在使用的 Profile 名称，尤其别把桌面端或自定义 Profile 一律当成 `web`。同一个根目录可以保存多份 Profile，修错对象不会改变当前启动结果。

| 现场线索 | 优先怀疑哪里 | 接下来验证什么 |
| --- | --- | --- |
| `dsh` 刚启动就退出，图形界面进不去 | Cordis 读配置或激活插件时中断 | 用默认模板开救援实例，再查原 Profile 的组合树 |
| 本地服务已起来，只有旧网页白屏，控制台出现 `SlotAssemblyError` | 旧页面正在使用过期的插件装配状态 | 强制刷新该标签页 |
| 桌面窗口能打开，无侧栏，多个接口返回 404 | 首次同步超时，或并发请求没能正常完成 | 在支持的打包版中从开发者工具重载；必要时完整退出再开 |
| 应用更新失败，或启动时提示 3080 已被占用 | 旧 `dsh` 没退出，或 Windows 后台服务仍持有文件 | 核对残留进程，必要时用另一端口启动以区分问题 |
| 可选组件启用后反复崩溃，管理页没有卸载入口 | 它是安装级 Bundle | 尝试关闭开关；进不去就检查 YAML 覆写 |

表中两种资源占用要分清：**端口占用影响监听，文件锁影响替换安装文件**。它们可以出现在同一次更新之后，但换端口只能验证前者。

## 服务还在跑：从代价最低的操作试起

### 浏览器能连上，为什么只看到背景？

`dsh web` 默认地址为 `http://127.0.0.1:3080`。如果白屏发生在重装、切换安装目录或后台重启之后，而且浏览器一直保留着旧标签页，打开开发者工具，看控制台有没有这条错误：

```text
SlotAssemblyError: scope 'session-maybe' rendered without an installed adapter
```

GitHub Discussion #8323（2027 年 1 月 29 日）给出的排查线索指向插件修订号：`artifactRevision()` 使用 `mtimeMs`、`ctimeMs` 和 `size` 计算 `rev`。即使文件内容一样，搬动或重新安装也可能改变元数据，让服务端产生不同的修订号。如果旧页面的热替换没能装配相应的 adapter，界面就可能被卸载。用 Windows 的 `Ctrl+F5` 或 macOS 的 `Cmd+Shift+R` 强制刷新，让页面按当前服务状态重新加载。刷新后若是连接失败，就回到终端查服务有没有退出。

端口冲突或需要直接看报错时，可以用 8080 启动 `web` Profile，并让它不要自动拉起浏览器：

```bash
dsh --profile web --port 8080 --no-open
```

如果这次能监听，访问 `http://127.0.0.1:8080` 检查界面。要是终端仍报 `ERR_MODULE_NOT_FOUND`，换端口解决不了模块加载。对于从磁盘路径或 Git 仓库接入的自定义扩展，去插件目录核对构建结果，尤其是入口指向的 `dist/` 是否真的存在。拉到 TypeScript 源码，并不等于已经生成宿主可加载的文件。

### 桌面端有窗口，快捷键却不刷新？

Windows 11 打包版可参考 GitHub Discussion #14858（2027 年 1 月 4 日）的故障线索。当 `app.isPackaged === true` 时，顶栏可能没有刷新菜单，`Ctrl+R` 和 `F5` 也可能不起作用。窗口仍响应而侧栏没数据时，可以按 `F12` 打开开发者工具，在 Console 执行：

```javascript
location.reload()
```

刷新后如果侧栏和请求同时恢复，就没有必要重置 Profile。若开发者工具打不开，彻底退出再启动，或根据下面的位置读取最新日志。

| 系统 | 日志与桌面应用数据可从这些位置查找 |
| --- | --- |
| macOS | `~/.dsh/logs/`、`~/Library/Logs/DeepSeek Harness`、`~/Library/Application Support/@deepseek-ai/dsh-desktop` |
| Windows | `%USERPROFILE%\.dsh\logs\`、`%APPDATA%\@deepseek-ai\dsh-desktop`、`%LOCALAPPDATA%\@deepseek-aidsh-desktop-updater` |

按故障发生的时间找最近一次启动记录，先读最早出现的异常及其调用堆栈。后续一串接口失败，可能只是某个插件没有成功启动的结果。只有确认安装包本身有问题，才值得走完整卸载流程：按《卸载 DSH 桌面端》的菜单路径 **管理 dsh 命令… → 移除** 解除全局 CLI 注册，再退出应用并用操作系统的常规方式卸载。清理残留目录前，确认 `~/.dsh/.credentials.yaml` 与会话数据已经备份。

## 宿主起不来：拿救援环境和原配置做对照

更新后双击没反应，先看任务管理器里有没有旧实例。Windows 如果启用过 `@deepseek-ai/dsh-cua-windows`，还要留意 `dsh-cua-windows.exe --shared-server`。GitHub Discussion #15213（2027 年 1 月 9 日）记录的情形是：窗口关闭以后，共享服务默认还会留在后台 600 秒（10 分钟），这段时间内可能仍锁着安装文件。准备再试更新或启动前，可结束本应用残留的 `DeepSeek Harness`、`dsh` 和 `dsh-cua-windows.exe` 进程。

接下来用干净的模板建立一组对照。救援实例借用内置的 `web` 模板，可以绕开原 Profile 里刚引入的扩展：

```bash
dsh rescue --from-default-profile web
```

救援能打开，只说明这一套精简组合可以运行。回头检查故障 Profile，结合已有启动日志看插件树。下面用 `web` 演示；桌面端或自定义环境要用各自的 Profile 名称。

```bash
dsh --profile web --dump-config
```

把输出里出现的包和最近的安装、升级记录对起来。如果日志停在某个插件附近，再核对它是否缺依赖、入口是否能解析、激活时有没有堆栈；不要仅凭输出末尾那一行判定是它。CLI 参数用法可对照仓库的 `docs/cli-help.zh.md`。

### 确认是第三方扩展，怎样从指定 Profile 移走？

退出主程序和相关服务，再交给内置包管理器删除。下面的 Bash 示例会提示输入 Profile 和包名，包名使用日志或配置里看到的完整名称：

```bash
read -r -p '故障 Profile（例如 web）: ' profile_name
read -r -p '待移除的完整包名: ' package_name
dsh plugin --profile "$profile_name" remove "$package_name"
```

手工删 Profile 里的 `node_modules` 容易让依赖目录和 lockfile 对不上。GitHub Discussion #13049（2027 年 1 月 13 日）提到过这种情况：pnpm 在后续启动时重新对账和安装，让故障看起来像是陷入了循环。卸载目标包以后，单独启动原 Profile，观察是否越过之前报错的阶段。

### 没有卸载按钮，或者改过 YAML 就报错？

以 `@deepseek-ai/dsh-cua-bundle` 为例，`optional: true` 表示它是可选功能，但它随安装包提供。管理页可以开关，通常没有把它当第三方包卸载的入口。能进入界面时用开关；界面进不去，就备份 `$DSH_HOME/profiles/<profile-name>/cordis.patch.yml`，在对应插件的现有节点下增加或修改这个字段：

```yaml
disabled: true
```

这是节点内的字段，不是可单独覆盖整个文件的配置。保存后如果出现 YAML 或 JSON 解析错误，检查缩进和文件开头。`U+FEFF` 可能来自编辑器写入的 UTF-8 BOM，肉眼看不到，却可能影响解析。可以在 VS Code 中将文件另存为 UTF-8 无 BOM，再启动同一 Profile，确认报错是否消失。

### 什么时候才值得用默认配置覆盖？

救援可以运行、原 Profile 仍反复失败，而且移除或禁用扩展后也没好转，这时再考虑恢复默认模板。操作前备份 `~/.dsh/profiles/<profile>/`，并核对输入的名称。

```bash
read -r -p '要重置的 Profile: ' profile_name
dsh --from-default-profile "$profile_name"
```

这条命令作用于目标 Profile，可能还原插件的启用状态、局部配置及其中的自定义模型路由。单独存放的会话历史与 `.credentials.yaml` 不会因这个操作被直接删除。能否找回原先那套模型选择，还要看路由是不是写在被覆盖的 Profile 里。

## 界面恢复了，怎样判断模型接入也恢复了？

能看到会话列表，只意味着界面已经重新连上宿主。用救援模板启动或重置 Profile 后，再到 **设置 → 模型 → 自定义模型 API** 检查协议、Base URL、API Key 和模型 ID 是否齐全。旧的凭据文件可能仍在，但新 Profile 不一定知道某个模型该走哪个端点。

| 选哪条链路 | 界面里怎么填 | 适合怎样使用 |
| --- | --- | --- |
| 厂商直连 | 按厂商文档选择 DeepSeek 官方协议或 OpenAI 兼容格式，填入厂商地址、控制台签发的密钥和模型 ID。DeepSeek 官方地址示例为 `https://api.deepseek.com` | 主要使用一家模型时，配置更直接；跨厂商调用时，需要分别维护账户、密钥和网络连通性 |
| OpenAI 兼容聚合 | 选择 OpenAI 兼容协议，将 Base URL 设为 `https://token173.net/v1`，使用 Token173 签发的密钥，并填写平台支持的模型 ID | 规划、代码等环节想在一个工作流里分别调度 DeepSeek、Claude、GPT 或 Gemini 系列时，可减少重复的端点和密钥配置 |

选择 Token173 这类聚合入口时，可以结合按量计费、统一密钥、国内网络接入和私有化部署需求评估。按量支出适合调用起伏较大的调试任务；实际延迟、可用模型与私有化条件，则以服务说明和测试结果为准。保存配置后可直接发起下一条请求，一般无需重启客户端来切换模型。

建议把恢复验收拆成两次：发一条短对话，确认基础请求能走通；再跑一次依赖目标插件和模型的 Agent 操作，确认组合配置也正常。只有单个模型失败时，核对它的 ID 与端点是否匹配；一启用某个扩展就闪退时，回到启动日志和插件树。这样既能保留会话和凭据，也能把问题限定在真正需要修复的一层。
