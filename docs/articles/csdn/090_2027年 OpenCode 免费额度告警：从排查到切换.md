> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 OpenCode 免费额度告警：从排查到切换

> **摘要**：OpenCode 在改代码途中弹出免费额度告警，先核对模型、授权和请求入口，再决定要不要换服务。这篇实战排查笔记给出等待额度恢复、订阅 OpenCode Go、自带 API Key 和接入 Ollama 的操作，并说明如何用最小请求定位模型不显示、鉴权失败和接口路径错误。

> **标签**：人工智能 / Agent / OpenCode / API配置 / Ollama

---

OpenCode 在改代码途中弹出 `Free usage limit reached`，我会先记下当前模型和启动目录，再决定要不要动配置。直接换 Key 有时能让任务继续跑，却也容易掩盖问题：同一份全局设置在另一个项目里工作正常，回到当前仓库又报错，真正该查的可能只是项目配置。

另一个容易混淆的提示是 `opencode’s free tier can only be used from within opencode`。前一句优先查用量，后一句优先查调用入口。把这两条线分开，往往几分钟就能判断是等额度恢复，还是给终端换一条推理链路。

## 先做一次最小请求，把限额和配置问题分开

OpenCode 自带的免费用量由其官方服务管理，与各模型厂商给 API 账号计算的用量分开。免费模型应在 OpenCode 支持的官方入口内使用；它的额度不能提取成一把独立的 API Key，也不能靠把 `baseURL` 改成转发地址来延用。如果请求由其他工具发起，看到入口限制提示时，先回到官方客户端验证。

如果已经在 OpenCode CLI 里，先查授权。第一条命令用来查看本地已保存的授权项；确认缺少相应凭据或需要重新授权，再跑第二条。授权列表能说明本地存了什么，但不能告诉你免费用量还剩多少。

```bash
# 查看本机当前保存的授权
opencode auth list

# 需要补登或刷新授权时运行
opencode auth login
```

回到交互界面，用 `/model` 核对实际选中的模型和所属 Provider。若本来打算用官方免费模型，就顺手检查 `~/.config/opencode/opencode.json` 和仓库里的 `./opencode.json`，确认没有把当前请求指到外部端点。然后发一条不带代码库上下文的短请求。官方入口、授权和模型都对，短请求仍返回限额提示，就按额度问题处理；若短请求能通，再逐步加回原任务需要的文件，排查究竟是哪一步出了变化。

如果只是偶尔遇到限制，等免费额度恢复即可。何时刷新、当前免费模型是否按日发放，以官方页面给出的规则为准，不必假设本地零点就能继续。平时做代码评审时，先圈出相关模块和文件，再按可独立验证的目标拆分任务，能少带一些无关上下文；光是新开会话、反复提交同一大段内容，并不会让额度更耐用。

## 先选下一步，再决定改不改 JSON

| 选择 | 成本怎么来 | 依赖什么环境 | 什么时候值得用 |
| --- | --- | --- | --- |
| 继续使用官方免费模型 | 不新增费用 | 能访问官方服务 | 偶发限额，手头任务可以等 |
| 订阅 OpenCode Go | 固定月费，按订阅页面为准 | 能访问官方服务 | 使用频繁，希望沿用现有客户端和账号 |
| 使用自己的模型 API | 按供应商的用量规则计费 | 能访问原厂或聚合平台的端点 | 想做多模型切换，或单独管理用量和预算 |
| 用 Ollama 在本机推理 | 机器资源和电费 | 准备完依赖与模型后可离线 | 要在内网工作，或代码不便交给外部服务 |

愿意付月费、又想少维护配置，可以在 OpenCode 官网查看并开通 OpenCode Go。用同一账号完成订阅后，通常不需要为了订阅去编辑 JSON；本地工作区和已有会话也不必迁移。回到客户端确认选中了订阅覆盖的模型，再跑一条短请求。套餐包含哪些模型、有哪些调用限制或并发规则，应以上线时账户页面显示的条款为准。

如果团队已经积累了原厂 API 凭据，或者需要按任务类型选模型，优先看自带 Key。这样，请求使用的是所选服务商的计费账户，OpenCode 免费池的用量不会决定这路请求能否继续；服务商自身的预算和速率限制依然有效。

## 给自有 API 接线：一组配置先跑通一个模型

OpenCode 的全局配置可以放在 `~/.config/opencode/opencode.json`，仓库专属设置放在 `./opencode.json`。两级设置会合并，项目文件中发生冲突的字段优先；只在全局声明的其他 Provider 不会因此自动消失。所以，某个模型在一个项目里突然不见了，别急着重写全局文件，先看看仓库有没有给同名 Provider 配了别的地址或环境变量。

自定义 Provider 至少要把三件事配在同一处：协议适配器、请求地址和模型清单。`models` 放在对应的 `provider` 条目下，清单的键要填服务端认可的模型 ID；`name` 是菜单中的显示名称。顶层 `model` 用 `Provider标识/模型ID` 指定默认项，前半段必须跟配置里的键对上。有 Key 却没有声明模型时，新接入的 Provider 可能有配置，但 `/model` 里没有可选择的模型。

密钥用 `{env:变量名}` 读取。下面是通用写法，直接接原厂或聚合接口时，请换成该配置实际引用的变量名。可以在启动 OpenCode 的终端里先设置，也可以按需放进 `~/.zshrc` 或 `~/.bashrc`。关键是启动 OpenCode 的进程确实继承了这个变量。

```bash
# 用实际密钥替换占位内容，再从当前终端启动 OpenCode
export MY_LLM_API_KEY='你的实际API_Key'
```

### 已有原厂账号：先测 DeepSeek 直连

如果平时主要用一个厂商，已有可用账单和稳定网络，直连一般更省事：模型名、用量和账单只需到原厂核对。DeepSeek、智谱 GLM、通义千问、OpenAI 和 Anthropic 都可以按各自接口接入；下面仅演示 DeepSeek 的 OpenAI 兼容端点，换厂商时要重新核对协议，不能只替换域名。

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "official-deepseek/deepseek-chat",
  "provider": {
    "official-deepseek": {
      "npm": "@ai-sdk/openai-compatible",
      "models": {
        "deepseek-chat": { "name": "DeepSeek Chat (Official)" },
        "deepseek-reasoner": { "name": "DeepSeek Reasoner (Official)" }
      },
      "options": {
        "apiKey": "{env:DEEPSEEK_API_KEY}",
        "baseURL": "https://api.deepseek.com/v1"
      }
    }
  }
}
```

先给 `DEEPSEEK_API_KEY` 赋值，再用 `deepseek-chat` 验证连接；确认成功后再从 `/model` 切到 `deepseek-reasoner`。如果前者正常、后者失败，检查后者的模型 ID、可用性和账号权限，比反复更换 Key 更有用。

### 经常跨模型：用 Token173 配一组入口

用 Claude 看重构方案，用 DeepSeek 或 Qwen 写脚本和单测，是选择聚合接口的典型理由。统一协议和凭据可以少维护几套客户端配置；代价是请求多经过一层，计费、模型映射、网络表现也得在这一层重新确认。对国内研发环境，可以先从实际办公网络试连，再看是否需要额外代理。团队需要更高并发或私有化部署时，应单独核验合同和服务能力，不能从兼容接口推断这些条件已经满足。

下面演示如何将 Token173 的入口注册成 `token173`。先设置 `TOKEN173_API_KEY`，再写入配置。模型显示名可自定义，实际提交给端点的 ID 要与平台当前公布的清单一致。

```bash
export TOKEN173_API_KEY='你的实际API_Key'
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "token173/deepseek-v4-flash",
  "provider": {
    "token173": {
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "apiKey": "{env:TOKEN173_API_KEY}",
        "baseURL": "https://token173.net/v1"
      },
      "models": {
        "deepseek-v4-flash": { "name": "DeepSeek V4 Flash" },
        "qwen3-flash": { "name": "Qwen3 Flash" },
        "glm-5-flash": { "name": "GLM-5 Flash" }
      }
    }
  }
}
```

想让这路接口承担日常开发，可以先拿同一份不含敏感内容的小任务跑直连与聚合两条链路，对照流式返回、错误频率和账单记录。体验接近时，再看上游模型是否可追溯、代码片段和会话会保留多久，以及更换服务时是否只需改 Provider 和环境变量。这样即使供应变化，团队也能在同一仓库里把默认模型切回已验证的端点。

不想维护手写 JSON，可以试开源桌面工具 CCSwitch（`ccswitch.app`）。在界面里添加 Provider、填 Base URL 和 Key、选择模型，再保存到 OpenCode。它还可以管理 Claude Code 和 Codex CLI 的配置。保存后重启 OpenCode，先验证菜单和请求都正常，再给其他工具套用同一组设置。

## 代码不能出网：用 Ollama 把推理留在本机

内网开发和代码保密有明确要求时，可以换到本地 Ollama。首次安装、获取模型和准备适配器通常要联网；离线运行前，先把这些依赖备齐。Linux 可用下面的安装命令，macOS 则先安装 Ollama 应用，再在终端执行后两步。

```bash
# Linux：安装 Ollama
curl -fsSL https://ollama.com/install.sh | sh

# 下载要用于代码任务的模型
ollama pull qwen2.5-coder:14b

# 尚未运行后台服务时，手动启动
ollama serve
```

如果桌面应用或系统服务已经在监听本机端口，不需要再启动另一个 `ollama serve` 实例。下面保留 Ollama 原生接口的配置方式，前提是当前 OpenCode 环境能加载所列适配器。

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen2.5-coder:14b",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/ollama",
      "name": "Ollama Local",
      "models": {
        "qwen2.5-coder:14b": { "name": "Qwen2.5 Coder 14B" }
      },
      "options": {
        "baseURL": "http://localhost:11434/api"
      }
    }
  }
}
```

原生适配器返回 `404` 时，先确认服务已启动，再看是不是适配器自己追加了 `/api`；如果是，把地址改为 `http://localhost:11434` 后重试。如果报的是适配器加载失败，改地址没有用，可以把同一条 Provider 的 `npm` 和 `options` 改用下列设置，走 Ollama 的 OpenAI 兼容端点，模型条目和默认模型保持不动。

```json
{
  "npm": "@ai-sdk/openai-compatible",
  "options": {
    "baseURL": "http://localhost:11434/v1"
  }
}
```

选本地模型时，先用函数补全、单文件修改这类任务试机器。大内存 Apple Silicon Mac 或带 NVIDIA 独显的机器可以尝试 7B 到 14B 的编程模型，例如 `qwen2.5-coder:7b`。M2/M3 Pro 及以上平台在一定配置下可把 20–40 token/s 当作参考，实际速度还取决于模型大小、量化方式和内存带宽。能流畅补全函数，也不代表适合做全库重构：要不要用云端模型，得把任务复杂度和代码能否出网一起考虑。

## 重启后按症状查，一次只改一个地方

保存 `opencode.json` 后，先退出并重新启动 `opencode`。如果改过 shell 的密钥配置，可以新开终端再启动。用 `/model` 核对 Provider 和模型，再发一条短请求，最后才回到原来的代码任务。这样看到下列现象时，容易知道是哪一步出错。

| 看见什么 | 优先检查 | 下一步怎么做 |
| --- | --- | --- |
| `/model` 里没出现新模型 | `models` 是否挂在目标 Provider 下，清单是否为空 | 增加有效模型 ID，重新启动后再看 |
| `401 Unauthorized` | 启动进程能否读到变量，Key 是否属于这个服务商 | 检查变量是否有值，并在控制台核对凭据；共享终端不要直接回显 Key |
| `404 Not Found` | 地址前缀、协议适配器与模型 ID | OpenAI 兼容接口若要求 `/v1`，配置到这一层即可，由适配器补全 `/chat/completions`；Ollama 则按所选协议核对 |
| 改完像是没生效 | OpenCode 进程是否真的重启，启动目录是否正确 | 从当前项目根目录重新启动，确认载入的是目标配置 |
| `Invalid API Key` 只在某个仓库出现 | 项目配置是否改写全局的 `apiKey` 或 `baseURL` | 对照两个配置文件，确认变量、凭据和端点属于同一路服务 |

排查做到最后，能否恢复工作就看三个信号：菜单显示的是预期模型，短请求能成功，所选服务的用量能对上。偶尔遇到免费限额，留着官方配置等恢复就行；频繁打断开发，再根据习惯选 OpenCode Go 或自带 API。代码要留在内网，就提前备好 Ollama，在断网条件下做一次验证。换方案前先跑通一个模型，后面再扩展，比一上来配满模型更容易查清问题。
