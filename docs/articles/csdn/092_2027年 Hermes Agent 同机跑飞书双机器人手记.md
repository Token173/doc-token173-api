> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Hermes Agent 同机跑飞书双机器人手记

> **摘要**：在 macOS 上给 Hermes Agent 增设飞书机器人，网关连上了，回复却可能跑到另一个实例。本文从一次错答排查入手，记录如何拆分飞书应用、Profile 与进程，迁移 Token173 的模型入口，并从两处配置找齐凭证，最后通过私聊和群聊交叉验收。

> **标签**：飞书 / 机器人 / Hermes Agent / WebSocket / 配置管理

---

私聊窗口里的名字没认错，日志里先跑起来的却是另一个机器人。切到群聊，只 @ 其中一个，两边又都冒出了推理记录。这样的故障，光盯着模型和提示词很难抓住：模型开始生成时，消息早就进了某个 Gateway。要查的是它从哪条长连接进来，落进了哪个 Profile。

这次的部署环境是一台 macOS 主机，运行 NousResearch 的 `hermes-agent` v2027.01.19。已有的 `default` 在用，另外计划增加两个飞书入口，分别服务 DeepSeek V4 和 Claude Code Sonnet 5.5 场景，模型请求走同一个 Token173 地址。排查过程中还有两件容易混进来的事：旧模型地址直连超时，以及盘点凭证时没在 `.env` 里找到 Claude 对应的变量。把三件事拆开看，处理顺序就清楚了。

## 给一条消息画出完整路线

我先给每个机器人列一行：`飞书应用 → WebSocket → Gateway → Profile → Provider → 模型`。这张表能说明哪里必须独立，哪里可以共享。飞书侧的 `FEISHU_APP_ID` 和 `FEISHU_APP_SECRET` 决定长连接以哪个应用的身份建联；模型侧的 API Key 用于调用推理服务。同一把模型 Key 可以供两个 Profile 使用，但不会给两个飞书机器人分配不同的事件入口。

飞书开放平台可以通过 Webhook 或 WebSocket 交付事件。这台 Mac 用的是长连接。假如两个 Gateway 拿同一份应用凭证上线，平台看到的是同一个应用有多个客户端，事件可能被其中一个连接接走。于是，即使两边的模型配置不同，也可能是接到事件的那个实例先回复。至于群里一次 @ 为什么触发了两份推理，不能只凭现象断言平台把同一事件广播了两次：还应对照两份日志的应用 ID、事件标识、时间和会话，区分应用身份复用、共享路由以及群消息处理逻辑。

本地也有一道边界。`default` 的配置放在 `~/.hermes/`，附加实例落在 `~/.hermes/profiles/<profile_name>/`。各自的 `config.yaml`、`.env`、`SOUL.md`、会话历史以及 Gateway 状态都应从对应目录核对。创建新实例时，`hermes profile create --clone default` 很容易把旧应用凭证和已有状态一同带过去。目录名换了，飞书看到的应用身份却没换；这是第一次启动前最值得查的一项。

## 先让仍在用的实例恢复模型请求

`default` 原先能正常服务，后来旧网关地址直连超时。远程协助时曾在 Windows 终端里打开 `vim`，但那一端没有 SSH 到目标 Mac，改动自然落不到实际运行 Hermes 的主机。操作前先确认终端所在机器和 `$HOME` 对应的用户，再改 `default` 的文件。

下面在 macOS 终端执行。提示出现后，输入配置里实际写入的**完整旧 Base URL**；如果旧值已经带 `/v1`，也一并输入。先确认匹配行都是要迁移的接入项，因为替换针对该文件中的所有字面匹配。macOS 自带的 `sed` 使用 `-i ''` 做原地修改，这里另外保留一份时间戳备份。

```bash
cfg="$HOME/.hermes/config.yaml"
printf '请输入配置中的完整旧 Base URL：'
IFS= read -r old_base
if [ -n "$old_base" ] && [ "$old_base" != 'https://token173.net/v1' ] && grep -Fq -- "$old_base" "$cfg"; then
  old_pattern=$(printf '%s' "$old_base" | sed 's/[][\.^$*#]/\&/g')
  cp -p "$cfg" "$cfg.backup-$(date +%Y%m%d-%H%M%S)" &&
    sed -i '' "s#${old_pattern}#https://token173.net/v1#g" "$cfg" &&
    hermes profile use default &&
    hermes config check &&
    hermes gateway restart
else
  printf '%s\n' '没有找到需要替换的旧地址，配置未修改。'
fi
```

`config check` 通过以后，再找 `default` 发一条测试消息。前者说明配置能过检查；后者才能把建联、鉴权和上游模型调用串起来验证。旧实例恢复之后，再调新机器人，日志里的请求失败就不会和原来的超时搅在一起。

## 从应用身份开始搭第二条链路

我把 `hermes3` 当作样板。每增加一个机器人，都在 [飞书开放平台](https://open.feishu.cn) 新建一个企业自建应用，分别完成这几项：

1. 启用机器人能力，从「凭证与基础信息」取出该应用的 `App ID`（`cli_...`）和 `App Secret`。
2. 根据收发消息与读取富媒体的需要，申请 `im:message` 和 `im:resource`。
3. 在事件订阅里选择长连接，添加 `im.message.receive_v1`。
4. 创建并发布版本，把参加私聊和群聊验收的人纳入可用范围。

接着创建一个空白 Profile。示例主机上的目录为 `/Users/rita_wang/.hermes/profiles/hermes3`，命令使用 `$HOME`，可以直接迁移到其他用户名的环境。

```bash
hermes profile create hermes3
hermes profile list
```

在新 Profile 的 `.env` 里填入刚配好的飞书凭证。以下写法适用于初次初始化；`>` 会覆盖原文件，已有配置的实例应编辑对应变量。示例里的两个值都需要替换。

```bash
(
  umask 077
  cat << 'EOF' > "$HOME/.hermes/profiles/hermes3/.env"
FEISHU_APP_ID=cli_xxxxxxxxxxxxxx
FEISHU_APP_SECRET=yyyyyyyyyyyyyyyyyyyyyyyyyy
EOF
  chmod 600 "$HOME/.hermes/profiles/hermes3/.env"
)
```

这次每个机器人都有自己的 Gateway，因此把新 Profile 的跨 Profile 复用路由关掉。以后执行检查或启动命令，也显式带上 `-p`，省得在不同终端里猜当前选中了哪个实例。

```bash
hermes -p hermes3 config set gateway.multiplex_profiles false
```

启动前可以查一遍 App ID。递归搜索可能命中备份、日志和历史配置，判断是否重复时，要回到当前准备上线的各份 `.env` 逐一对照。记录应用 ID 即可，排查笔记里无需收集 App Secret。

```bash
grep -rn "FEISHU_APP_ID" ~/.hermes/
```

## Claude 的 Key 为什么没有出现在清单里

当时我先从已有的 `hermes2` 入手，只列出 `.env` 中符合条件的变量名。这个办法适合快速摸底：终端里看得见名称，实际密钥不出现在输出里。

```bash
src="$HOME/.hermes/profiles/hermes2/.env"
awk -F= '/^[A-Za-z_][A-Za-z0-9_]*=/ && $1 ~ /KEY/ && $1 !~ /^FEISHU_/ {print $1}' "$src"
```

那次扫描得到四项：

```text
DEEPSEEK_API_KEY
KIMI_API_KEY
VOLCENGINE_API_KEY
TAVILY_API_KEY
```

这个输出只回答了「这份 `.env` 里有哪些匹配的名字」。沿着 `hermes_cli/providers.py` 和 `main.py` 对照该版本的配置路径，会发现向导有两种落盘方式：内置 Provider 的凭证可以写进 `.env`，例如 `DEEPSEEK_API_KEY`；通过自定义网关接入时，凭证可以跟着 `custom_providers` 的条目，存在 `config.yaml` 的 `api_key` 字段里。

因此，下一步应该先查实际选中的 Provider，再查对应条目。一份独立的 Claude 节点片段长这样：

```yaml
custom_providers:
  - name: token173-claude
    base_url: https://token173.net/v1
    model: claude-sonnet-5-5
    api_key: sk-xxxxxxxxxxxxxxxxxxxx
```

名称 `token173-claude` 是配置里的节点别名；`claude-sonnet-5-5` 才是这份配置向网关提交的模型标识。排查时可以比对别名、地址和模型字段，再确认对应节点的 Key 是否已经填好。仅凭 `.env` 没有 Claude 字样，无法判断这个实例是否具备调用 Claude 的凭证。

## 同一个模型入口，按机器人选默认节点

打开新 Profile 的配置文件，将下面的键合并到现有 YAML；文件已有 `model` 或 `custom_providers` 时，编辑已有段落，避免加出第二个同名顶层键。

```bash
nano "$HOME/.hermes/profiles/hermes3/config.yaml"
```

```yaml
model:
  name: claude-sonnet-5-5
  provider: custom:token173-claude

custom_providers:
  - name: token173-claude
    model: claude-sonnet-5-5
    base_url: https://token173.net/v1
    api_key: sk-replace-with-your-key

  - name: token173-deepseek
    model: deepseek-chat
    base_url: https://token173.net/v1
    api_key: sk-replace-with-your-key
```

这里给 `hermes3` 选的是 Claude 节点。另一个机器人走同样的建应用和建 Profile 流程，在它自己的 `model` 块里选择 `custom:token173-deepseek`，把 `name` 对应改成 `deepseek-chat`。DeepSeek V4 是这次的接入场景，示例配置用的请求标识仍然是 `deepseek-chat`；上线时要核对网关给该账号暴露的模型映射。定义两个自定义节点，也不会让同一条消息自动调用两个模型，默认发往哪里由当前 Profile 的 `model` 决定。

统一 Base URL 后，Hermes 侧只需维护同一个模型服务地址，但模型可用性、鉴权和限流仍要按实际请求核验。两个 Profile 共用一把模型 Key 时，也要按共享用量观察并发；把 Gateway 拆开不会改变上游对该 Key 的配额。由于 YAML 里也可能有明文密钥，备份、同步和贴日志时，要像处理 `.env` 一样对待它。

## 同步时只补目标实例缺的条目

凭证已经在 `default` 配好的话，可以复用选定的模型节点。下面的脚本从 `~/.hermes/` 向 `hermes3` 补配置：只考虑两个指定别名，只接收指向当前网关的节点，目标有同名条目时保留目标值。`.env` 则只补允许名单里的模型变量，既不会照搬飞书凭证，也不会因为某个变量名以 `_KEY` 结尾，顺手把搜索服务的凭证带过去。

脚本适合在手动填写自定义节点之前运行，使用 Hermes 虚拟环境中的 PyYAML 和 python-dotenv。如果已经照上面的 YAML 建好了节点，记得自行替换占位 Key：脚本不会覆盖同名条目。若实际维护凭证的是 `hermes2`，把 `src` 改为该 Profile 的目录。

```bash
"$HOME/.hermes/hermes-agent/venv/bin/python" - << 'PY'
import sys
from pathlib import Path

import yaml
from dotenv import dotenv_values, set_key

root = Path.home() / '.hermes'
src = root
dst = root / 'profiles' / 'hermes3'
source_cfg = src / 'config.yaml'
cfg, env = dst / 'config.yaml', dst / '.env'

if not source_cfg.is_file() or not cfg.is_file() or not env.is_file():
    sys.exit('请先确认来源和目标配置存在，并初始化目标 .env')

old_cfg = yaml.safe_load(source_cfg.read_text(encoding='utf-8')) or {}
new_cfg = yaml.safe_load(cfg.read_text(encoding='utf-8')) or {}

allowed_nodes = {'token173-claude', 'token173-deepseek'}
expected_url = 'https://token173.net/v1'
custom = new_cfg.get('custom_providers') or []
existing_names = {node.get('name') for node in custom}
added = 0
for node in old_cfg.get('custom_providers') or []:
    name = node.get('name')
    if name in allowed_nodes and name not in existing_names and node.get('base_url') == expected_url:
        custom.append(node)
        existing_names.add(name)
        added += 1

if added:
    new_cfg['custom_providers'] = custom
    cfg.chmod(0o600)
    cfg.write_text(yaml.safe_dump(new_cfg, allow_unicode=True, sort_keys=False), encoding='utf-8')

allowed_keys = {'DEEPSEEK_API_KEY', 'KIMI_API_KEY', 'VOLCENGINE_API_KEY'}
source_env = dotenv_values(src / '.env', interpolate=False) if (src / '.env').is_file() else {}
target_env = dotenv_values(env, interpolate=False)
env.chmod(0o600)
filled = 0
for key, value in source_env.items():
    if key in allowed_keys and value and not target_env.get(key):
        set_key(str(env), key, value)
        filled += 1
env.chmod(0o600)

print(f'新增 {added} 个 Provider，补齐 {filled} 项模型环境变量。')
PY
```

如果两个计数都是零，可能是目标已有对应配置，也可能是来源的别名或地址没有匹配上。先核对 `custom_providers` 里的名称和 URL，再决定是调整名单还是手动填写；`model` 默认项仍由目标 Profile 自己选择。

## 验收时故意让两个机器人待在同一个群

先检查 `hermes3`、启动独立 Gateway，再翻看自己的日志。另一个实例也各跑一遍，始终用相应的 Profile 名称和日志路径。

```bash
hermes -p hermes3 config check &&
  hermes -p hermes3 gateway start &&
  hermes -p hermes3 gateway status
```

```bash
tail -n 30 "$HOME/.hermes/profiles/hermes3/logs/gateway.log"
```

看到 `WebSocket connected` 可以确认连接已建立；如果日志同时打印 `cli_...`，就把它与飞书后台的应用 ID 对一次。接下来要验证的是消息有没有到对地方：

1. 分别私聊两个机器人，用不同的测试文本。确认发给 A 的消息只在 A 的 Gateway 里引发推理，再反向验证 B。
2. 把两个机器人加进同一个测试群，轮流只 @ 一个。对照双方日志，区分「看到了群事件」和「实际开始推理或回复」。
3. 分别确认两个实例选择的模型标识。重启其中一个 Gateway，再给另一个发消息，检查它是否仍能正常接收和回复。

如果双方都做了推理，先比对日志里的事件标识和应用 ID；如果只有正确的实例启动了推理、随后却失败，就沿该 Profile 的 Provider 去查地址和凭证。能从日志里定位失败发生在哪一段，比先换一遍 Key 更省时间。

## 多开的进程，换来多清楚的边界

同机部署也可以走共享 Gateway。对这类需要让代码、客服或分析机器人各自维护会话的场景，我更愿意为每个实例保留一份明确的状态目录和一份能单独看的日志。代价是进程和内存随实例增加。

| 比较项 | 各用一个 Profile 和 Gateway | 共享 Gateway，开启 Multiplex | 从 `default` 整体克隆 |
| --- | --- | --- | --- |
| 状态边界 | 配置、会话、Memory 和插件按 Profile 核对 | 底层进程共用，依赖内部路由 | 新目录可能携带旧凭证和会话 |
| 消息排查 | 可按应用 ID 和实例日志逐一定位 | 需要在同一份日志里区分各路事件 | 启动前要逐项找出复制来的冲突配置 |
| 资源开销 | 每个 Gateway 约 80–120 MB，实际以当地进程观测为准 | 一个 Gateway，常驻开销较低 | 多进程开销之外，还可能带上闲置状态 |
| 合适场景 | 同机长期运行的多个职能机器人 | 资源紧张时的轻量验证 | 单机器人整套配置的备份或迁移 |

以后再碰到「机器人答错窗口」，我会先找那条测试消息进了哪份日志，再看对应进程用哪个飞书应用上线。只有消息确实走到了指定 Profile，才轮到查 `custom_providers` 和模型凭证。部署验收最终也落在这条路径上：私聊点谁、群里 @ 谁，都能从应用 ID 一路查到实际发起推理的实例。

模型接入地址：[Token173](https://token173.net/v1)。
