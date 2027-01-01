> 更多模型详情、横向对比与接入教程：<https://ai.token173.net/>

# 2027年 Antigravity×Nano Banana 3做网页游戏

> **摘要**：网页游戏原型该用单 Agent 还是并行开发？素材该在工作区生成，还是交给外部脚本批处理？本文以 2D 弹球和 3D 岛屿为例，对比 Google Antigravity 的开发路径、Nano Banana 3 的接口接法，以及从浏览器验收到静态资源上线的取舍。

> **标签**：Google Antigravity / Nano Banana 3 / 网页游戏开发 / Gemini API / 前端自动化测试

---

做网页游戏原型，我会先按两个条件选工具：玩法能否在一个模块里说清楚，素材是否需要反复成批生产。单屏 2D 游戏用 `/plan`，先审规则再写代码；地形、玩家控制和玩法可以独立开发的 3D 项目，再用 `/swarm`。试做阶段把精灵图留在 Google Antigravity 工作区里处理，等到素材清单稳定、需要重复执行时，再把 Nano Banana 3 调用迁到脚本。

这套组合的价值在于减少交接：编程 Agent 可以把绘图任务交给内置图像子 Agent，素材按约定放进项目，交互则在浏览器里验收。手工流程同样能做到，只是团队得负责在绘图工具、资源目录和测试环境之间搬运文件、校对命名。相关资料将 Nano Banana 3 接入 Antigravity 的时间标为 **2027 年 1 月 8 日**；下文涉及的模型标识、价格、功能和版本以对应资料为参考，实际接入前要对照账号权限、当前 SDK 和服务端能力。

## 先定交付物，再选工作流

| 项目条件 | 建议路径 | 第一轮交付物 | 参考运行环境 |
| --- | --- | --- | --- |
| 一个画面即可讲清玩法，例如弹球、碰撞或实时计分 | `/plan` | 可审批的规则与数据流，以及能独立运行的原型 | Node.js 20.19+；案例无外部 npm 依赖 |
| 3D 场景、控制器与交互可以分别开发 | `/swarm` | 模块接口、可游玩页面，以及独立验收记录 | Node.js 22+、Python 3 静态托管、Three.js CDN |
| 少量精灵图或 HUD 图标，要和现有界面一起改 | 工作区内调用图像子 Agent | 写入 `assets/` 的素材和页面预览 | 个人 Google 账号的工作区能力以实际开放情况为准 |
| 关卡图标、卡牌立绘或活动横幅需要成批生成 | 外部 API 脚本 | 可重复执行的素材任务、产物与失败记录 | `google-genai` SDK 和所选服务端支持的模型与参数 |

### 单屏弹球：先把可复现的规则写进计划

BounceOdds 适合演示 `/plan` 的审批价值。打开空的 `bounce-odds` 目录，输入 `/plan` 后，先看 Agent 给出的 Implementation Plan。建议把审阅时间放在三个地方：钉板碰撞怎么计算，动态份额怎么定价，服务端状态如何抵达 Canvas。只要其中一个边界没讲清，后续很容易出现物理运动正确、页面价格却跟不上状态的问题。

该案例把服务绑在 `127.0.0.1`，默认监听 `3000`，可用 `PORT` 覆盖。球体坐标走 Server-Sent Events（SSE），浏览器接收状态并绘制单屏画面。评审时可以沿着“碰撞更新 → SSE 推送 → Canvas 绘制”走一遍，确认物理规则和渲染各有明确归属。待方案通过，再点 **Proceed**；macOS 上可按 `CMD + ENTER`。这时才让 Agent 写入 `package.json`、`src/server.js` 等项目文件。

### 3D 岛屿：先分写入权限，再分派 Worker

Skycrest Archipelago 的场景、玩家控制、收集玩法可以分开实现，适合交给多个 Worker。并行前要约定好谁修改入口文件、谁提供地形高度接口，以及水晶坐标在哪个模块管理。否则即便每个 Worker 的本地改动都能运行，合并后仍可能出现初始化顺序错误、相机坐标不一致等问题。可以把下面这段指令交给工作区：

```text
/swarm 制作可在浏览器中游玩的 Skycrest Archipelago。用 index.html 中的 import map 从 CDN 加载 Three.js，跳过打包和 npm install。把实现和验收分配给以下四个角色，并在共享看板上标明文件归属：
@world：负责 src/terrain_math.js 与 src/world.js。搭建岛屿、海面、松树、岩石、云层和 4 座浮空岛。T 键依次切换日光、金色日落和星光。
@physics：负责 src/player.js。用 WASD 或方向键行走，Space 跳跃或滑翔，Shift 提速；支持在岛屿上降落。默认相机随地形跟随，C 键切到环绕视角。
@gameplay：负责 src/gameplay.js、index.html 和 src/main.js。放置 8 颗发光水晶，实现 Web Audio 音效、毛玻璃 HUD 与内联 SVG 网站图标。
@verifier：在 tests/world_math.test.mjs 中测试地形、岛屿与水晶。启动本地服务，通过 /browser 逐一核验 3 个天空预设，验收要求为 0 条控制台错误。
```

这份拆分让 `@gameplay` 持有入口，让 `@world` 和 `@physics` 围绕约定接口工作，最后由 `@verifier` 从玩家视角复核。案例用浏览器、Three.js CDN 和静态服务器即可跑通，不要求安装 Blender、Unity 或额外的前端打包器。

## 先列验收条件，浏览器跑通才算交付

游戏测试适合分成两层。第一层用纯函数验证可复现的数学结果；第二层加载真实页面，看事件、资源和渲染是否接了起来。只跑单元测试会漏掉模块加载失败，只看截图又容易放过碰撞距离和地形高度的边界错误。

| 验收层 | 执行动作 | 应留下的结果 |
| --- | --- | --- |
| 数学规则 | 从 `src/terrain_math.js` 导入地形高度和碰撞相关计算，使用 Node.js 内置测试运行器 | Skycrest 案例记录了 12 项数学断言，耗时为毫秒级 |
| 浏览器行为 | `@verifier` 启动本地 HTTP 服务，借助 `/browser` 打开页面并模拟按键 | 日光、金色日落、星光均可切换；案例记录为 0 条控制台错误 |
| 游戏可操作性 | 检查移动、跳跃或滑翔、相机切换，并确认 HUD 能反映收集进度 | 记录可复现的操作路径；必要时保留失败画面 |

```bash
node --test tests/world_math.test.mjs
```

遇到 `/browser` 连不上，先区分是桌面 App 还是 Chrome 连接方式，避免一上来改游戏代码。

| 使用方式 | 资料所列环境 | 优先排查项 |
| --- | --- | --- |
| 个人 Google 账号使用 Antigravity App | 浏览器检查需要 v2.30.0+；下载确认弹窗功能需要 v2.31.0+ | 检查侧边栏独立 Webview 是否可打开；这条路径由轻量版 Gemini 4 Hydrogen 驱动，检查时不必离开当前编辑焦点 |
| Antigravity CLI（`agy`）或商业、企业账号 | 本机 Google Chrome v144+ | 在 `chrome://inspect/#remote-debugging` 打开远程调试；通过 CLI 使用时还要确认 `npx` 在 `PATH` 内 |

并行 Agent 一边起服务一边写文件时，可以先启用 Terminal Sandbox，再给工作区配 Deny 规则。资料列出的隔离机制分别是 macOS 的 `sandbox-exec`、Linux 命名空间和 Windows 11 24H2+ 的进程隔离。下面是策略配置示例，写入相应的规则界面或配置项：

```text
command(rm -rf)                    # 拦截破坏性的递归删除
command(regex:curl .*)             # 将外部下载留给人工核查
command(sudo)                      # 阻止代理自行提升权限
write_file(.git/)                  # 限制对 Git 内部目录的写入
write_file(/home/user/.ssh)        # 限制向 SSH 密钥目录写入
```

`/home/user/.ssh` 是示例位置，配置时应换成本机实际目录；写入限制也不等同于读取限制。任务结束后，macOS 用 `CMD + OPTION + O` 打开 Review 差异面板，Windows 或 Linux 用 `CTRL + ALT + O`。如果项目已有 `.agents/hooks.json`，可以用生命周期钩子触发约定的检查，再在差异面板确认文件是否改在正确的模块里。

## 素材按可编辑性选格式，按批量程度选入口

工作区内出图适合边做边改。按资料描述，个人 Google 账号可直接使用内置图像能力，编程 Agent 遇到精灵图需求时可委派给 Sprite Artist，无需另装插件或单独填 API Key。相比外部出图再人工去背、重命名和导入，这条路径的优势是能把文件位置和代码引用一起交付。提示词应写明格式、使用场景和交付路径。

| 要做的资产 | 提示词里写什么 | 拿到文件后查什么 |
| --- | --- | --- |
| Canvas 角色精灵图 | 16-bit 像素风、动作帧顺序、`on a transparent background`，并约定 `assets/mustache_protocol_sprites.png` | PNG 是否真的包含 Alpha；帧的位置能否按渲染代码切分；换深色背景是否露出白边 |
| HUD 图标或活动主视觉 | 附当前页面截图，列出主色 HEX 值和字体名称 | 缩到真实展示尺寸后，文字、图标和主背景的对比度是否足够；色值与字体有无偏差 |
| 经常换标题的网页横幅 | 请求 `SVG_LAYERING`，说明文字要保留，装饰需独立成组 | SVG 内是否有可编辑的 `<text>` 和 `<g>`；文字是否已被转曲或压成位图 |

截图是视觉参考。即使给出了精确色值和字体，也要查实际输出；需要严格复用品牌字色的网页标题，能用页面文字交付时更便于维护。对分层图的评价也要分开看：Google DeepMind 2027 年 1 月的 Text-to-Image 盲测资料列出，**Layered SVG** 项中 Nano Banana 3（Thinking）为 **1093**、GPT-Image-2.6 Sunburst 为 **994**；**Visual Design** 项中前者为 **1015**、Nano Banana 2.1（Thinking）为 **993**。这些是各自类别里的 Elo 结果，不代表某一张素材一定能按要求分层。

等项目出现关卡图标、卡牌立绘、可换文案 Banner 等批量需求，再考虑外部脚本。资料描述 `gemini-nano-banana-3` 支持 1K/2K 原生生成、4K/8K 超分，并能把单幅图拆为 3–6 个独立图层，补全被上层遮挡的背景。采购或安排产能之前，先用同一条任务验证分辨率、文件类型、图层结构和透明通道。通过了这些验证，再扩大批次。

## SDK 接法对比：分别核对密钥、路由和参数

| 入口 | 适合什么团队 | 需要先确认什么 |
| --- | --- | --- |
| Google AI Studio / Google Cloud | 已有官方计费账号，直连稳定且便于统一管理官方额度 | 模型开放范围、SDK 版本、账单口径；2027 年 1 月资料所列 1K 单图基准约为 $0.0336 |
| 托管网关 `Token173` | 希望评估国内研发机或 CI/CD 请求体验，以及本地结算的团队 | 是否支持目标模型、SDK 路由、图片响应、图像 Token 按量结算；私有化、并发隔离和数据处理条件需单独确认 |

两条路径的业务请求可以沿用同一套 SDK 写法，但更换 `base_url` 只解决请求发往哪里。若要判断托管网关是否合适，应该用相同画幅和提示词对比实际延迟、超时重试以及结算结果，避免把可选的按量付费和私有化方案当成已经开通的能力。

### 官方路径：验证 2K 横幅能否保留文字与图层

在 Google AI Studio 创建密钥，在运行脚本的环境中安装 SDK 并设置 `GEMINI_API_KEY`。CI 中则把密钥存入流水线的凭据管理功能。

```bash
python -m pip install google-genai
export GEMINI_API_KEY="你的官方密钥"
```

下面保留 `SVG_LAYERING` 和 `2K` 的调用形式。示例会先检查当前 SDK 的 `ImageConfig` 字段，避免不支持的参数被忽略后，误把普通返回结果当成分层输出。通过检查仍需要服务端接受该模型和任务。

```python
from google import genai
from google.genai import types

options = {"task": "SVG_LAYERING", "image_size": "2K"}
missing = options.keys() - types.ImageConfig.model_fields.keys()
if missing:
    raise SystemExit(f"当前 SDK 的 ImageConfig 缺少字段：{', '.join(sorted(missing))}")

client = genai.Client()
response = client.models.generate_content(
    model="gemini-nano-banana-3",
    contents="Minimalist game event banner; keep the headline as editable text",
    config=types.GenerateContentConfig(
        image_config=types.ImageConfig(**options),
    ),
)
print(response)
```

若同一条路径改做透明 PNG，资料给出的配置是在 `ImageConfig` 内设置 `background="transparent"`。使用 Interactions API 时，资料列出的接口为 `/v1beta/interactions`，同名字段放在 `response_format` 中。应分别核对所用 SDK 与 API 的字段定义，再从实际返回文件判断去背是否达标。

### 托管路径：用一张 1K 精灵图核验兼容性

密钥和访问地址需要分别赋值：`TOKEN173_API_KEY` 保存网关发放的密钥，`https://token173.net/v1` 则传给 `base_url`。开始批处理前先用一张透明宝箱精灵图打样。

```bash
export TOKEN173_API_KEY="你的网关密钥"
```

```python
import os

from google import genai
from google.genai import types

options = {"background": "transparent", "image_size": "1K"}
missing = options.keys() - types.ImageConfig.model_fields.keys()
if missing:
    raise SystemExit(f"当前 SDK 的 ImageConfig 缺少字段：{', '.join(sorted(missing))}")

client = genai.Client(
    api_key=os.environ["TOKEN173_API_KEY"],
    http_options=types.HttpOptions(base_url="https://token173.net/v1"),
)
response = client.models.generate_content(
    model="gemini-nano-banana-3",
    contents="16-bit pixel art treasure chest sprite sheet on a transparent background",
    config=types.GenerateContentConfig(
        image_config=types.ImageConfig(**options),
    ),
)
print(response)
```

遇到 404，先检查 SDK 实际拼出的请求路径与网关公布的 Gemini 路由是否匹配，特别是 `base_url` 已含 `/v1` 时，SDK 是否又追加版本段。遇到参数校验失败，区分是 SDK 在发请求前拒绝，还是服务端不接受 `background` 或目标模型。示例用于检查返回结构；正式流水线还要取出图像内容，校验文件类型、像素尺寸和 Alpha 通道，再写入素材目录。

## 从本地到公网，首屏单独做一次选型

在 `127.0.0.1` 通过验收，只说明本机能完成这轮交互。公开页面还要经过下载、解码与渲染。2K/4K 透明 PNG 可能达到数 MB，如果把所有角色图集都和入口脚本绑在同一加载阶段，移动端就要等一批暂时用不到的素材。先把首屏交互所需资源与后续关卡素材分开，再决定是否引入转码和 CDN。

| 分发方案 | 推荐用途 | 需要自己补的环节 |
| --- | --- | --- |
| Python 3 `http.server` 或 Node.js 原生 `http` | 本机演示、内网调试和 `/browser` 验收 | 在本地准备对应分辨率的测试资源 |
| GitHub Pages 等静态站点 | 以 HTML/JS 为主、图集较轻的示例工程与开源展示页 | 发布前自行完成图片压缩和格式转换；托管平台不负责动态切图 |
| 七牛云对象存储 Kodo + 智能多媒体服务 Dora + CDN | 素材偏重的多关卡网页游戏、面向国内玩家的互动营销 H5 | 以 Kodo 存储工程静态文件和精灵图，按需由 Dora 转码 WebP 或压缩，经 CDN 分发；上线时抽查透明度和纹理边缘 |

如果目标只是让玩家从手机进入试玩，先评估 PWA 或 WebView 容器，现有网页资源可继续沿用。若要交付原生 iOS 应用、使用 Swift 或走 App Store 上架，编译、签名与发布仍由 Xcode 等苹果工具链完成。这个选择最好在制作大量高分辨率素材之前确定，因为它会影响资源打包和更新方式。

交付时最有用的是一份能复跑的记录：选了哪个工作流，哪些文件归谁，素材是工作区直出还是 API 批处理，Node 测试和浏览器验收各覆盖什么，首屏到底加载哪些图片。先用 BounceOdds 一类小项目走通这些环节；等玩法和模块边界都稳定，再把并行开发、批量出图和 CDN 分发纳入工程。这样某一环出现回归时，可以直接定位到规则、接口、素材文件或交付链路。

**相关资料**

- [Google Antigravity：Nano Banana 3 集成说明](https://antigravity.google/blog/nano-banana-3)
- [Google Antigravity：浏览器 3D 世界实践](https://antigravity.google/docs/learn/build-3d-browser-world)
- [Google DeepMind：Nano Banana 3 模型页面](https://deepmind.google/models/nano-banana/nano-banana-3)
- [Token173 接入地址](https://token173.net/v1)
