> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 给 DeepSeek Harness 换零件：从模型接入到插件开发

> **摘要**：用一次从启动到扩展的实践，拆解 DeepSeek Harness 如何管理模型、界面与工具。文章对比官方直连和兼容网关的配置方式，解释 Cordis 的服务、事件与卸载机制，再用编程番茄钟检验插件设计，并给出联调与上线前的检查要点。

> **标签**：Agent / Harness / TypeScript / 插件架构 / 大模型API

---

如果现有的 AI 编程助手已经能读代码、跑命令，你还愿意为了换一个模型，顺带搬走会话记录、改造工具接口，再让同事适应一套新界面吗？DeepSeek Harness 把这个问题变成了具体的工程选择：保留手头能用的部分，只替换妨碍当前工作流的那一层。下面先跑通 Web 工作台和模型请求，再拆开看这些组件为什么能换，最后用一个编程番茄钟检验插件的边界。

## 先装什么，才能打开工作台？

先检查 Node.js。DeepSeek Harness（命令简称 `dsh`）要求版本满足 `^22.19.0` 或 `>=24.0.0`。在这两条路径里选 LTS 版本更省事；别拿 Node 23 碰运气，它不落在给出的版本范围内。

```bash
node -v
```

如果手上还是 `v18.x`，可以用 `nvm` 切到 Node 24。Windows 用户可从 [nvm-windows 的发布页](https://github.com/coreybutler/nvm-windows/releases) 获取 `nvm-setup.exe`，装好后再执行对应的版本切换命令。

```bash
nvm install 24
nvm use 24
node -v
```

最后一条应显示 `v24.x.x`。确认版本后，直接用 `npx` 启动，不必先全局安装 CLI。

```bash
npx @deepseek-ai/dsh web
```

首次执行需要下载依赖，等启动完成再访问 [http://127.0.0.1:3080](http://127.0.0.1:3080)。页面能打开，只说明 Web 运行时已经启动；能不能对话，还要看模型配置和实际请求。此时先别急着装插件，先拿最短的提示词做一次连通性测试，后续排错会少一层变量。

## 模型应该直连，还是放到统一网关后面？

只用 DeepSeek 时，直接去 [DeepSeek 开放平台](https://www.deepseek.com/platform/) 创建 API Key。回到工作台，在 `Settings` → `Models` 找到默认的 DeepSeek 卡片，填入密钥并保存，再选 `DeepSeek-V4-Pro` 或 `DeepSeek-V4-Flash` 发一条测试消息。界面里的密钥输入是只写的；保存后界面显示引用，实际凭据落在 `$DSH_HOME/.credentials.yaml`，默认位置为 `~/.dsh/.credentials.yaml`。只写不等于磁盘加密，这个文件仍应按密钥文件管理，不能随着配置一起提交。

如果同一工作台还要在 DeepSeek、Claude 或 GPT 之间切换，可以把适配器指向兼容 OpenAI 协议的网关。以 **Token173** 为配置示例：共用一个 Base URL 和一套凭据，可以减少逐家维护账号、配置和额度的工作；对长任务而言，链路是否更稳则要用自己的网络和实际请求验证。模型是否开放、可用额度以及输入能力，也以账号和网关的实际配置为准。

在界面里操作，路径是 `Settings` → `Models` → `Add a custom provider`。先挑好 `Provider ID`，例如 `relay-gateway`，因为保存以后不能直接改名。接着把 Base URL 填为 `https://token173.net/v1`，协议选 `openai-completions`，填好 API Key，再录入实际可用的模型 ID。`deepseek-v4-pro` 和 `claude-5-5-sonnet` 是下面示例使用的标识，不代表每个账号都已开通。

习惯用文件管理设置的话，可在启动 `dsh` 的 Shell 中设置环境变量，再把下面的配置合并进 `~/.dsh/settings.yaml`。不要把密钥直接写进 YAML；从另一个终端启动时，也要确认那个进程能读到同一个环境变量。

```bash
# 将占位字符串替换为网关签发的密钥
export TOKEN173_API_KEY="sk-your-key-from-token173"
```

```yaml
agent-default-model:
  provider: relay-gateway
  model: deepseek-v4-pro

llm-pi-ai:
  providers:
    relay-gateway:
      api: openai-completions
      baseURL: https://token173.net/v1
      apiKeyEnv: TOKEN173_API_KEY
      compat:
        supportsDeveloperRole: false
        maxTokensField: max_tokens
      models:
        - id: deepseek-v4-pro
        - id: claude-5-5-sonnet
          input: [text, image]
```

这里有两处细节容易被跳过。`agent-default-model.provider` 必须和 `providers` 下的键一致，否则配了地址也无法命中默认路由。`compat` 则是在声明这条链路的请求形状：不使用 `developer` 角色，输出上限字段采用 `max_tokens`。`input: [text, image]` 仅声明该模型可以接收图片，是否真能收图要由所选模型和网关共同决定。

如果界面自动获取列表时请求 `GET /models` 得到 `404`，先确认网关是否提供列表接口；没有的话就手填模型 ID。遇到 `401` 则先检查凭据、地址和账号权限，别把鉴权失败当成正常现象。最有用的检验始终是发起一次真实对话：列表能加载，并不保证模型请求会成功；列表不可用，也不一定挡住已知模型的调用。

## 那么，Harness 在一次 Agent 请求里负责什么？

DeepSeek Harness 是采用 MIT 协议发布的 TypeScript Agent 运行时。它提供 Web UI 和 CLI，把模型接入、工具调用、会话记录和任务循环接起来。`DeepSeek-V4-Pro` 才是这个例子里负责推理的模型；同一个 Harness 工作台可以把这部分工作交给别的模型或网关。

举个例子：你让 Agent 修改一个文件，界面接收任务，Agent Loop 推进步骤，模型适配器发出请求，工具注册表提供文件操作，沙箱限制执行环境，会话日志记录发生过的操作。关键在于，这条链路里的组件有明确的挂载点，甚至负责推进步骤的循环本身也可以换。

| 运行环节 | 组件要解决的事 | 可替换的例子 |
| --- | --- | --- |
| Agent Loop | 决定何时请求模型、何时调用工具 | Standard、Code Mode、自定义决策流程 |
| Model Adapter | 选择模型和调用协议 | DeepSeek V4 Pro、Claude、GPT、本地模型或聚合网关 |
| Tool Registry | 提供可调用的操作 | 文件读写、Shell、通过 `modsearch` 联网搜索 |
| Sandbox | 约束工具实际在哪里执行 | 本地进程隔离、Docker 容器、远程 SSH 环境 |
| Session Log | 保存和回查会话过程 | 本地追加式记录、数据库持久化 |
| Web UI / TUI | 展示流程并接收输入 | 默认 Web 工作台、`dsh-TUI`、定制主题 |

这个划分对内部平台尤其有用。公司若只要求模型走统一出口，就只改模型路由；如果执行策略要求代码进入容器，可以优先替换沙箱，保留模型和界面。在迁移前逐个验证接口，比同时更换六层后再猜哪里出错容易得多。

## 拔掉插件时，谁负责收拾现场？

负责生命周期管理的是 Cordis。它加载插件、解析依赖、安排初始化，也提供卸载时清理资源的机制。比如一个侧栏插件依赖会话服务，初始化顺序应该先让服务就绪，再挂载侧栏；侧栏卸载后，会话服务仍可供其他组件使用。

```text
服务：生产者注册能力 ──→ 消费者读取或调用
事件：发布者报告变化 ──→ 订阅者收到通知
清理：插件登记撤销操作 ──→ 卸载时释放资源
```

**服务**适合回答“谁能帮我做这件事”。文件读写能力和 `llm-pi-ai` 的模型调用能力都可以通过服务暴露。**类型化事件**适合回答“刚刚发生了什么”。例如输入到达或任务结束，订阅方按事件类型取得需要的字段，不必把逻辑硬塞进发布方。**可逆副作用**决定热插拔是否可靠。插件如果占用了端口、启动了计时器、加了界面节点或创建了临时文件，就应把释放动作绑定到自己的生命周期。

这里最容易误读的是“可逆”：运行时可以执行已登记的清理操作，却没办法自动撤销已经发出去的 HTTP 请求、已经推送的提交，或外部系统拒绝回滚的写入。开发插件时，把本地清理和外部动作分开设计。测试热插拔也别只看页面元素有没有消失：卸载后再触发一次旧事件，确认没有残留监听；重新挂载后，再看看同一事件会不会触发两次。

## 它和 LangGraph、AutoGen 解决的是同一道题吗？

三者都能出现在 Agent 项目里，抽象层次却不同。要表达一个任务怎样分支、循环和回到某一步，LangGraph 的节点与边更直观；要组织多个角色协作，AutoGen 的 Agent 和消息交互更贴近问题；要替换一个可交互工作台里的模型路由、执行环境或整段循环，Harness 的插件边界才是主要看点。

| 选型问题 | DeepSeek Harness | LangGraph | AutoGen |
| --- | --- | --- | --- |
| 首先定义什么 | 运行时插件和服务依赖 | 图、节点、边和状态流转 | Agent 角色及其通信 |
| 通常从哪扩展 | 在配置里挂载组件 | 增加节点或调整边 | 定义 Agent 或修改交互逻辑 |
| 对接交互层 | 自带 Web UI 与 CLI，界面也可扩展 | 通常由应用对接界面 | 通常由应用对接界面 |
| 去哪里找过程记录 | 查询追加式会话日志 | 按图状态、检查点及追踪配置查看 | 按消息记录及追踪配置查看 |
| 怎么理解热插拔 | 有生命周期和撤销机制可用 | 图定义更新与运行时插件卸载是不同问题 | 角色或团队更新与运行时插件卸载是不同问题 |
| 开发语言 | TypeScript | Python / JS | Python / .NET |

这里比较的是框架的核心抽象，不是给各自整个生态做功能有无的判定。会话日志也有自己的边界：它能帮助回查落盘的消息、工具调用和结果，但不应理解为总能拿到模型未对外暴露的内部思考过程。Claude Code、Codex 则更适合放在编程工具这一层比较：若现成工具已经符合日常需求，开箱体验往往比组件替换能力更值钱。

## 装哪个社区插件，最容易看出架构差别？

挑一个你每天都遇到的麻烦。经常在编辑区和侧栏之间跳转，可以试 `DSH-better-sidebar`；要在输入时用 `@` 引用文件，看 `dsh-at-file`；想让纯文本模型处理截图，则可试 `modlens`。它会把图片整理成含 OCR 文字与版面信息的结构化 JSON，再交给后续环节，不会把纯文本模型变成原生视觉模型。想观察记忆能力如何接入，还有 `dsh-mnemon` 可供研究。

下面分别是 GitHub 来源的安装格式，以及两个可对照的包安装命令。第一条里的仓库与引用名是占位符，须先换成真实值。如果没有全局 `dsh`，可像第二条一样通过 `npx` 调用 CLI。

```bash
dsh plugin --profile web add "github:owner/repo#ref"
npx -y @deepseek-ai/dsh plugin --profile web add @liustack/modlens@latest
dsh plugin --profile web add dsh-better-sidebar@latest
```

安装后若看不到变化，先确认命令与网页实例用的是同一个 `web` profile。前端资源没有刷新时可试 `Ctrl/Cmd + Shift + R`，涉及服务端加载时则按插件要求重启 `dsh web`。演示环境可以尝试 `@latest`；给团队复用的配置更适合固定已经审过的版本或 Git 引用。

桌宠 `dsh-kun-like-pet` 展示了另一类扩展：博主鱼皮借助 Creator Mode 让 AI 协助开发，再通过 GitHub MCP 插件把项目推到仓库。它说明工作台也能成为插件的开发环境。至于自动生成的代码能不能挂载、生成物能不能推送，仍要分别检查，尤其要看文件访问和网络请求。

## 怎样用番茄钟检验事件与界面的边界？

给 `dsh-pomodoro-timer` 定一个小目标：在 Web 页面右下角放一个浮窗，提供 **25 分钟专注、5 分钟休息**。专注开始时禁用对话输入；到点就按当前会话生成工作小结，开始休息时恢复输入。输入锁只影响用户界面，不应拦截插件提交的摘要请求，也不应依赖模型成功返回才能解除。

先建项目，保留模板生成的脚本和入口约定。

```bash
npx create-dsh-plugin dsh-pomodoro-timer -t webui
cd dsh-pomodoro-timer
```

先把核心事件逻辑放进 `src/pomodoro.ts`。下面是可独立运行的例子：`services` 和 `onEvent` 表达插件的能力与事件处理，计时、浮窗、输入锁及摘要请求通过端口接入。`Ports` 是示例自定义的接口，不是 Cordis 的 SDK 类型。接到 Web 工作台时，由生成模板的入口负责把这些接口适配到当前版本提供的能力。

```ts
type TimerEvent =
  | { type: 'timer:started' }
  | { type: 'timer:completed'; sessionId: string }
  | { type: 'timer:break' };

type Ports<Timer, UI> = {
  createTimerService: (focusMinutes: number, breakMinutes: number) => Timer;
  createFloatingWindowUI: () => UI;
  lockChatSession: () => void;
  unlockChatSession: () => void;
  generateWorkSummary: (sessionId: string) => Promise<void>;
};

export function createPomodoroPlugin<Timer, UI>(ports: Ports<Timer, UI>) {
  return {
    id: 'pomodoro-timer',
    name: 'AI 编程番茄钟',
    services: {
      timer: ports.createTimerService(25, 5),
      ui: ports.createFloatingWindowUI(),
    },
    async onEvent(event: TimerEvent): Promise<void> {
      switch (event.type) {
        case 'timer:started':
          ports.lockChatSession();
          break;
        case 'timer:completed':
          await ports.generateWorkSummary(event.sessionId);
          break;
        case 'timer:break':
          ports.unlockChatSession();
          break;
      }
    },
  };
}
```

还没接 Web UI 时，可以用 Node 24 跑一次事件验证。把下面文件存为项目根目录的 `pomodoro-smoke.mts`，再执行 `node pomodoro-smoke.mts`。它只验证阶段和会话 ID 传递，不会真的发送模型请求。

```ts
import assert from 'node:assert/strict';
import { createPomodoroPlugin } from './src/pomodoro.ts';

let chatLocked = false;
const summarizedSessions: string[] = [];
const pomodoro = createPomodoroPlugin({
  createTimerService: (focus, rest) => ({ focus, rest }),
  createFloatingWindowUI: () => ({ position: 'bottom-right' }),
  lockChatSession: () => { chatLocked = true; },
  unlockChatSession: () => { chatLocked = false; },
  generateWorkSummary: async (sessionId) => {
    summarizedSessions.push(sessionId);
  },
});

assert.deepEqual(pomodoro.services.timer, { focus: 25, rest: 5 });
await pomodoro.onEvent({ type: 'timer:started' });
assert.equal(chatLocked, true);
await pomodoro.onEvent({ type: 'timer:completed', sessionId: 'demo-session' });
assert.deepEqual(summarizedSessions, ['demo-session']);
await pomodoro.onEvent({ type: 'timer:break' });
assert.equal(chatLocked, false);
```

真正的集成在模板入口 `src/index.ts`：把 `createPomodoroPlugin` 接到模板提供的插件生命周期，注册计时与界面能力，再把阶段变更转交给 `onEvent`。计时服务负责发出事件；浮窗负责展示倒计时、提供启动入口；摘要实现则按 `sessionId` 读取 Session Log，只取本轮专注时间内的相关记录，再交给当前模型。几条接口分开后，换摘要模型不用改计时器，调整界面也不用重写阶段逻辑。

让休息事件独立于摘要请求完成：就算网关超时，用户也该能继续输入。还应在卸载时取消计时、移除订阅和浮窗，并恢复被本插件锁住的输入框。把这些清理工作写在入口适配层，才能实际检验 Cordis 的生命周期钩子，而不仅是检验一段 TypeScript 分支。

入口接好后，在项目的 `cordis.patch.yml` 中登记挂载项：

```yaml
- insert:
    - id: pomodoro-timer
      name: './src/index.ts'
```

使用模板提供的命令构建或启动开发模式。下面两组选一条路径，不必在前台运行的 Web 进程后面再串起另一个开发服务。

```bash
pnpm install
pnpm run build
pnpm dsh web
```

```bash
pnpm run dev
```

页面联调时，先从浮窗启动专注，确认输入框变成不可编辑状态。到点后检查小结有没有读对会话，尤其是在用户中途切换会话的情况下。休息开始时检查输入恢复；再模拟摘要调用失败，确认计时状态不受影响。最后在倒计时期间卸载插件，验证过期回调不会继续锁输入或发请求。

## 做完以后，怎样发布，什么能力还要自己补？

先确认仓库没包含 API Key、凭据文件和本地会话记录，再提交代码。下面的推送命令以 `main` 为分支；显式初始化该分支，可以避免不同 Git 默认设置带来的差异。

```bash
git init -b main
git add .
git commit -m "feat: AI 编程番茄钟插件"
git remote add origin https://github.com/YOUR_USERNAME/dsh-pomodoro-timer.git
git push -u origin main
```

推送前先创建 GitHub 远程仓库、替换用户名。发布后可以给仓库加 `dsh-plugin` topic，便于社区索引发现；是否已经收录，仍需到索引里确认。

插件能装，并不代表它可以拿到生产权限。个人工作台可以从一个侧栏或视觉扩展开始；团队落地要先弄清插件继承了哪些文件、Shell 和网络权限，特别是允许 Agent 在内存里试装插件的 Creator Mode。人工确认能挡住误点，挡不住所有代码问题，试运行宜放在受限的沙箱里。对于 Developer Preview 阶段的 Harness，也别直接把多租户隔离和细粒度审计当成已经具备的企业能力。

如果今天只做一次试用，我会留住默认工作台，先接一个能稳定调用的模型，再挂载一个可以随时卸载的小插件。验证方式很实在：换掉模型路由，工具还能照常工作；拔掉计时插件，浮窗消失、输入恢复、后台不再发摘要请求。做到了这两件事，再决定要不要把团队的工具链迁进来。
