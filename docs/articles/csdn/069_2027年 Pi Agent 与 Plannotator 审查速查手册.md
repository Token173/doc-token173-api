> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Pi Agent 与 Plannotator 审查速查手册

> **摘要**：在 Pi Agent 中单独安装 Plannotator 扩展，即可用本地浏览器审方案、逐行看代码，并把批注送回当前会话。本手册整理 Windows 部署命令、Token173 网关配置、计划审批与差异复审的操作路径，同时标出工具权限、版本兼容和远程访问的边界。

> **标签**：Pi Agent / Plannotator / 代码复审 / Git Diff / 模型网关

---

终端里让 Agent 干活，最需要人盯住的是两个时点：**方案写好、还没动源码**，以及 **改动落地、还没提交**。前者要能指出计划里的哪一步有问题，后者要能把意见挂到实际改动的文件和行。靠终端文字描述也能完成，但文件一多，来回解释位置的成本就上来了。

[Plannotator](https://github.com/backnotprop/plannotator) 在这两个时点提供本地浏览器界面：审方案时选中文字批注，验收代码时沿文件树查看 Diff。需要返工时，反馈直接交给同一个 Pi 会话处理。项目采用 MIT / Apache-2.0 双许可；以 2027-01-01 的仓库快照为准，约有 15,878 Stars，当时最新的 CLI Release 为 `v0.29.8`。下文走独立的 Pi 扩展路线，对应扩展版本 `0.29.9`，不要把这两个版本号当成同一个组件。

## 先决定装哪一层

| 你要做什么 | 安装选择 | 理由 |
|---|---|---|
| 在 Pi 里审批方案、审 Git 改动、给 Markdown 批注 | 只装 `@plannotator/pi-extension` | 包内已有 `plannotator.html`、`review-editor.html` 和 `sem-diff` 等资源，基本工作流不依赖全局 CLI |
| 通过外部脚本调用 `plannotator`，或用一个桌面收件箱处理多个 Agent 的消息 | 在扩展之外补装 CLI | `plannotator inbox` 等跨会话能力需要独立的可执行文件 |
| 希望安装器替多个 Agent 配置集成 | 使用官方安装器 | 默认会探测已安装的 Claude Code、Codex、OpenCode、Gemini CLI 等工具，并可能改动相应配置 |

Windows 上的官方安装入口如下。已经有几套 Agent 在用、只想调整 Pi 时，跳过这个入口，使用下一节的单包命令。若只缺 CLI，可选安装器的 `-Minimal` 模式，仅补二进制，保留各 Agent 的现有配置。

```powershell
irm https://plannotator.ai/install.ps1 | iex
```

## Windows 起步：版本、安装和清理

- **Pi：** 扩展要求 `>= 0.79.1`；示例 Windows 环境使用 `1.6.0`，满足门槛。
- **Node.js：** 建议选 `22.23.4+`、`24.22.1+` 或 `26.12.1+`。这些版本移除了信任已失效的 eMudhra 证书链。示例环境中的 `v24.14.0` 会在 Pi 启动时收到扩展内 `runtime-tls.ts` 发出的提示，本地审查仍可运行。

先试用可以用 `-e` 随 Pi 启动一次，不必写入全局扩展配置。想长期使用，再执行常规安装。

```powershell
# 仅在本次启动时载入
pi -e npm:@plannotator/pi-extension
```

```powershell
# 持久安装到 Pi
pi install npm:@plannotator/pi-extension
```

维护时要区分宿主和扩展：`pi update` 更新 Pi 自身，扩展更新要加 `--extensions`。以下两条命令按需分别执行。

```powershell
# 更新 Pi 扩展
pi update --extensions

# 从 Pi 中移除 Plannotator 扩展
pi remove npm:@plannotator/pi-extension
```

## 模型请求走哪里：先让 Pi 连上网关

浏览器负责展示材料和收集意见；规划、执行、按批注返工，以及 **Ask this session** 的回复，都由 Pi 当前会话使用的模型产生。切换模型入口时，配置落在 Pi 一侧，无须在审查页面再接一遍。

| 配置项 | 示例 |
|---|---|
| 网关 | Token173 |
| API 协议 | OpenAI 兼容 |
| Base URL | `https://token173.net/v1` |
| 鉴权 | `Bearer sk-...` |

PowerShell 可以为当前 shell 及其启动的 Pi 进程准备环境变量。把占位值换成自己的密钥；若所选 Pi 提供商未读取这组变量，就在 Pi 的提供商配置里明确填写端点与鉴权信息。

```powershell
$env:OPENAI_BASE_URL = "https://token173.net/v1"
$env:OPENAI_API_KEY = "sk-替换为你的密钥"
```

**按阶段指定模型。** 全局配置放在 `~/.pi/agent/plannotator.json`，随项目维护则放在 `<项目目录>/.pi/plannotator.json`。先确认 Pi 中已注册 ID 为 `token173` 的提供商，再让扩展在 `phases` 里引用它。示例的规划和执行都选 `claude-sonnet-5-5`，分别使用 `medium` 和 `high`；要把两个阶段分给不同模型，可分别填写各阶段的 `model`。

```json
{
  "executionMode": "automatic",
  "phases": {
    "planning": {
      "model": {
        "provider": "token173",
        "id": "claude-sonnet-5-5"
      },
      "thinking": "medium",
      "activeTools": ["grep", "find", "ls", "plannotator_submit_plan"],
      "statusLabel": "⏸ plan"
    },
    "executing": {
      "model": {
        "provider": "token173",
        "id": "claude-sonnet-5-5"
      },
      "thinking": "high"
    }
  }
}
```

有两个容易误判的配置行为：

- **手动换过模型：** 如果你在规划期间用 Pi 切了模型，批准方案时扩展尊重这次选择，不会强制应用 `phases.executing.model`。
- **自定义工具数组：** `phases.planning.activeTools` 会覆盖整份默认列表。想留下 `grep`、`find` 或 `ls`，就把它们写进新数组；`plannotator_submit_plan` 会由扩展兜底保留。

## 审查卡 A：源码还没改，先把计划定下来

第一次跑流程，选一个独立的 Git 仓库作为工作目录。可以直接以规划模式启动 Pi：

```powershell
pi --plan
```

如果会话已经打开，用 `/plannotator-plan-mode` 或 `Ctrl+Alt+P` 切换。看到 `⏸ plan` 后再交代任务。此时 Agent 可用 `grep`、`find`、`ls` 探索目录和相关代码；写入范围收紧到工作目录中的 `.md`、`.mdx` 计划文件，不能趁规划动源码或运行破坏性命令。单份方案通常用 `PLAN.md`，需要分开维护时可放到 `plans/<short-name>.md`。

```text
idle → planning → executing → idle
          │             ▲
          │ 提交方案    │ Approve
          ▼             │
       浏览器审计划 ────┘
          │
          └── Deny + 批注 → Pi 修改计划 → 再次送审
```

1. **送审。** Agent 先调查仓库，再把操作拆成带 `- [ ]` 的 Markdown 清单，调用 `plannotator_submit_plan`。浏览器打开 `plannotator.html` 后，提交工具就会返回，Pi 结束当前轮并等候反馈。终端看起来已经空闲，**规划态的写入限制仍然有效**。
2. **打回。** 发现步骤缺失或选型不合适时，在页面中选中相应文字，把修改要求留在段落旁边，再按 **Deny**。Pi 收到结构化反馈后修订同一份计划文件并重提。拿不准某一步的理由，可以先从侧栏选 **Ask this session**，让当前会话结合已掌握的信息解释。
3. **确认修订。** 再次打开的审查页会展示 **Plan Diff**。先核对上轮意见对应的删除和新增，再决定用 **Approve** 放行，还是用 **Approve with notes** 附上执行提醒。
4. **看执行。** 批准后扩展转入 `executing`，恢复 `read`、`bash`、`edit`、`write`。Agent 逐项实施，可通过工具更新完成项，也可以发出 `[DONE:n]` 标记。Pi 顶部的 Checklist 最多展示 10 行，整体进度另见状态栏，例如 `📋 3/5`。

**中途撤出：** 浏览器已经打开方案时，在 Pi 按 `Esc` 不会结束审查。决定放弃本次规划，要用 `/plannotator-plan-mode` 或 `Ctrl+Alt+P` 退出规划态。

## 审查卡 B：代码已经改好，提交前按行验收

改动尚未 `git commit` 时，在 Pi 输入框执行下面的命令。本地审查页通过文件树切换文件，双栏视图对照改动前后，语义 Diff 辅助识别代码移动和重命名。

```text
/plannotator-review
```

| 审查对象 | 命令或选项 | 如何选 |
|---|---|---|
| 当前工作目录 | `/plannotator-review` | 检查眼下这一轮尚未提交的改动 |
| 另一个项目目录 | `/plannotator-review <目录路径>` | 直接指定仓库或 Git worktree |
| 远端 PR | `/plannotator-review <PR_URL>` | 将远端 PR 拉到本地审查视图中浏览 |
| 特定版本控制后端 | `--git` / `--gitbutler` | 显式选择后端；GitButler 需要 PATH 中有 `but >= 0.21.0` |
| 已导出的补丁 | `--patch-file <path>` | 没有仓库上下文时，也能打开静态统一 Diff |

在 `review-editor.html` 里，可以把多条修改建议分散标在各自的行上，检查完所有文件后再一次性发回 Pi。碰到某处改动看不懂，先用 **Ask this session** 问理由。若 Agent 正在执行后台任务，**Ask when it finishes** 会把问题排到当前轮之后，**Interrupt and ask now** 则会立即中断当前任务来处理提问。

**只想圈文档或上一条答复？** 这两种场景不必打开代码 Diff：

- `/plannotator-annotate <file>`：载入本地 Markdown，以选区为单位留批注。
- `/plannotator-last`：从上一条 Agent 回复打开批注视图，把针对某段内容的追问送回会话。

## 出现意外时，按现象查配置

| 现象 | 要检查什么 |
|---|---|
| 斜杠命令可以手动审查，Agent 却找不到主动审查或投递工具 | `plannotator` 与 `plannotator_inbox` 默认关闭。Pi 请求会携带已启用工具的完整 JSON 定义，这两项约带来 800 Token 的额外开销，也会影响提示缓存。确实需要时，再用 `PLANNOTATOR_AGENT_TOOL=1`、`PLANNOTATOR_INBOX_TOOL=1` 或 `~/.plannotator/config.json` 启用所需工具。 |
| Pi 内的 Plan 和 Review 正常，shell 却找不到 `plannotator` | 独立扩展只覆盖 Pi 内的审查流程。外部脚本和跨 Agent 的 `plannotator inbox` 需要另外安装 CLI。 |
| Pi 跑在 SSH 主机或容器里，需要在本机浏览审查页 | `PLANNOTATOR_REMOTE=1` 会让服务监听 `0.0.0.0`，默认端口 `19432`，没有登录鉴权。用 SSH `LocalForward` 转发到本机，或仅在受信任的隔离内网中访问；不要把这个端口映射到公网。 |

## 按工作场景选审查界面

| 关注点 | 终端文本 | IDE Diff / Chat | Pi 中的 Plannotator |
|---|---|---|---|
| 如何指出计划改哪儿 | 在会话里引用文字或描述步骤 | 在编辑器里找计划文件，再回到聊天窗口提意见 | 直接选择文本留批注，重提后在 Plan Diff 里核对 |
| 如何验收代码 | 浏览 `git diff`，跨文件时要来回定位 | 与编辑上下文衔接紧，适合边看边改 | 文件树配合双栏语义 Diff，意见可以集中回传 |
| 谁决定何时能写源码 | 纯文本流程通常依赖模型遵守会话约定 | 取决于 IDE 的权限模式 | 扩展用会话状态限制规划期写入，放行后恢复执行工具 |
| 换工具要付出什么 | 每种 CLI 的交互习惯可能不同 | 通常随 Cursor、VS Code 等编辑器变化 | Pi、Claude Code、OpenCode、Codex 等可经各自集成使用相似的审查界面 |
| 上手要记哪些东西 | 已有终端与 Git 命令即可开始 | 通常使用现成面板 | 要理解状态切换，以及 `plannotator.json` 中的覆盖行为 |

如果日常改动主要由 Pi 完成，先用独立扩展跑一次实际验收：选一处计划步骤打回，确认二次提交能看出改动；批准执行后，再找一处代码变更验证行内意见能回到会话。这两步都顺畅，就足以支撑日常的方案把关和提交前复审。等到 Claude Code、Pi、Codex 等多个 Agent 并行工作，审查请求开始分散在不同会话里，再加装 CLI，用 `plannotator inbox` 集中收发。
