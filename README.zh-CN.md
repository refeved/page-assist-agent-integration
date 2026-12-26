# Page Assist Agent Integration

简体中文 | [English](README.md)

把自建的 Agent 接进浏览器侧边栏。浏览网页时直接和运行在自己机器或自己服务器上的
QwenPaw Agent 对话，网页内容由你显式选择后才发送。

## 这个项目做什么

[Page Assist](https://github.com/n4ze3m/page-assist) 是一个开源的浏览器 AI 侧边栏，
原生面向本地模型（Ollama 等）。本项目为它增加一条 **Remote Agent** 通道：消息不再
发给模型 API，而是发给一个远程 Agent 运行时，由该 Agent 带着自己的会话、工作区记忆
和工具策略来回答。

第一版后端是 [QwenPaw](https://github.com/agentscope-ai/QwenPaw)。共享的 HTTP 与 SSE
契约保持宿主无关，其他 OpenClaw 类 Agent 可以通过适配层接入。

## 解决什么问题

在浏览器里用 AI，通常得在三种处境里选一种：

- 云端订阅侧边栏：开箱即用，但网页和问题都交给第三方，能力也由服务商决定。
- 本地模型侧边栏：数据不出门，但没有 Agent 的会话记忆、工具和审批。
- 自建 Agent：这些都有，但入口在终端或自己的 Web UI 里。看网页时要来回切换，
  网页内容还得手动复制粘贴。

本项目把自建 Agent 接到浏览器侧边栏这个入口上，并且：

- **用你自己的 Agent 回答**：请求进入所选 Agent 的正常运行路径，复用它的会话历史、
  工作区记忆和工具策略，不另起一套 Agent 循环。
- **网页内容由你决定**：当前页正文或选中文字，显式选择后才发送，不自动采集。
- **不复制状态**：不向浏览器复制记忆，不引入客户端向量库，不重复发送完整远程历史。
- **不多一个服务**：频道在 QwenPaw 进程内运行，浏览器直连宿主，不部署中继服务。
- **不越过权限**：批准和拒绝仍走 QwenPaw 原生审批。浏览器是新入口，不是权限裁决方。

## 运行效果

浏览网页时，在侧边栏与 Remote Agent（QwenPaw 后端）多轮对话：

![Page Assist 侧边栏连接 Remote Agent](docs/assets/page-assist-remote-agent-sidepanel.png)

截图来自 v0.1.0 发布组合，拍摄于浏览 GitHub 页面时；v0.1.1 布局相同，但侧栏用
配置的 Agent 名称标识回复。截图中的 Agent 名称和对话内容仅用于演示。

## 亮点

- **在成熟前端上加一条通道，而不是再造一个侧边栏**：复用 Page Assist 的网页读取与
  聊天体验，本地模型路径保持独立可用。
- **浏览器直连宿主进程**：频道插件安装进 pip 发布的 QwenPaw 并在其进程内运行，
  没有浏览器与 Agent 之间的中继服务。
- **契约与宿主解耦**：请求、响应、SSE 事件和错误语义定义在 `contracts/`，
  QwenPaw 只是首个后端。
- **远程视图按能力渲染**：界面能力由 `provider-capabilities.ts` 统一判定，
  不挂载本地消息控制器。
- **组合可复现**：发布版本在独立分支上把每个组件固定到 tag 或提交，再为该分支打 tag。

## 当前能力范围

Remote Agent 与本地模型是两条独立路径，能力并不相同：

| 远程可用 | 远程不可用 |
| --- | --- |
| 文字聊天 | 本地 RAG、联网搜索、MCP |
| 显式网页／选区分享 | 临时聊天、逐会话模型参数 |
| 图片／文件／网页截图附件上传，以及回复中展示的媒体（图片就地预览，图片与文件均可保存） | OCR、Page Action、WebMCP |
| 浏览器内审批（批准／拒绝，原生策略裁决） | 消息编辑重生成、分支、继续生成 |
| 当前实例内的会话历史、新建会话 | 跨重启历史恢复、断线自动恢复 |
| 语音输入、TTS 朗读、快捷 Prompt（浏览器本地实现） | — |

Firefox 不显示 Remote Agent 入口，请使用 Chromium 浏览器。当前界面与协议细节见 Fork 的
[Remote Agent 指南](https://github.com/refeved/page-assist-agent-usage/blob/feat/qwenpaw-remote-channel/docs/qwenpaw-remote.md)。

## 界面与配置

浏览器把远程路径显示为 **Remote Agent**，与 **Local models** 并列。切换器位于侧边栏
header 的 Page Assist 字样之后。QwenPaw 是首个后端实现，不是 Provider 名称；协议和
存储标识继续使用 `qwenpaw` 命名空间。

本地既没有 provider 记录、也没有保存过 Ollama URL 时，界面显示 Provider 选择，并在
选中后内联展开连接表单；之后可在 options 和侧栏设置的独立 Remote Agent Tab 中配置。
该路径不需要 Ollama 配置。独立 Web UI 不新增远程发送入口，仍使用原有本地发送路径。

![首次启动时的 Provider 选择，Remote Agent 已选中](docs/assets/page-assist-first-setup.png)

首次启动时侧边栏会询问对话方式；选中 Remote Agent 后连接表单就地展开。截图为尚未
保存任何连接时的选择页面。

![侧栏设置中的 Remote Agent Tab](docs/assets/page-assist-remote-agent-settings-tab.png)

侧栏设置的 Tab 栏中，Remote Agent 与 General Settings、OpenAI Compatible API 和
Manage Models 并列。截图为中文界面，组件与协议名称保持英文。

## 工作区组成

本仓库通过一个可复现的 west 工作区，协调 Page Assist 浏览器扩展与 Agent 宿主适配。
工作区包含六个相互独立的 Git 仓库：

| 路径 | 职责 |
| --- | --- |
| `integration/` | 本仓库：west 清单、架构、共享 API 契约及跨仓库检查 |
| `qwenpaw/` | 未修改的 QwenPaw 上游源码参考；运行插件不需要此检出 |
| `openclaw/` | 未修改的 OpenClaw Gateway 上游源码参考，以 clone depth 1 拉取 |
| [`qwenpaw-channel-page-assist/`](https://github.com/refeved/qwenpaw-channel-page-assist) | 独立安装、在宿主进程内运行的 Page Assist 频道插件 |
| [`openclaw-channel-page-assist/`](https://github.com/refeved/openclaw-channel-page-assist) | OpenClaw Gateway 的 Page Assist 频道插件；同一契约上的第二个宿主 |
| `page-assist/` | Page Assist Fork，包含 Remote Agent Provider 界面和传输层；QwenPaw 是首个后端 |

五个项目检出是 west project，**不是 Git submodule**。`west.yml` 记录它们的来源 URL
和版本：QwenPaw 指向官方上游，OpenClaw 以 depth 1 指向其发布 tag，Page Assist 指向个人 Fork
`refeved/page-assist-agent-usage`，两个插件分别指向
[refeved/qwenpaw-channel-page-assist](https://github.com/refeved/qwenpaw-channel-page-assist)
与
[refeved/openclaw-channel-page-assist](https://github.com/refeved/openclaw-channel-page-assist)。

## 快速开始

### 预编译下载（可选）

不想本地构建扩展时，从
[GitHub Releases](https://github.com/refeved/page-assist-agent-integration/releases/tag/v0.1.3)
下载资产 `page-assist-chrome-v0.1.3.zip` 或 `page-assist-edge-v0.1.3.zip` 并解压。
每个压缩包内就是解压即用的扩展根目录，
在浏览器扩展页选择“加载已解压的扩展程序”直接指向解压目录即可。两个构建都包含
Remote Agent 入口。不发布 Firefox 包：Firefox 完全没有 Remote Agent 入口，
构建出来只是原版本地模型扩展，对本发布组合没有价值。插件无需构建，可直接使用 tag 源码归档
`https://github.com/refeved/qwenpaw-channel-page-assist/archive/refs/tags/qwenpaw-channel-page-assist-v0.1.3.zip`，
解压后按插件 README 安装。

### 初始化

```bash
west init -l integration
west update
west list
```

`.west/` 目录会创建在 `integration/` 旁边；三个项目会检出到 `qwenpaw/`、`page-assist/`
和 `qwenpaw-channel-page-assist/`。

`west update` 会同时拉取插件仓库，并检出清单指定的 revision。

在已经初始化的工作区中，修改 `west.yml` 后运行：

```bash
west update
```

revision 为分支时 west 检出对应分支，为 tag 或提交时处于 detached HEAD。
`main` 跟踪开发分支，请先在项目仓库提交并推送，再运行 `west update`。
不要用 `west update` 管理未提交的工作。

### 安装 QwenPaw 与频道插件

在已有 QwenPaw Python 环境中：

```bash
python -m pip install qwenpaw==2.3.1.post1
qwenpaw plugin install /path/to/qwenpaw-channel-page-assist
```

配置步骤见插件仓库的
[README](https://github.com/refeved/qwenpaw-channel-page-assist/blob/main/README.md)。

修改仓库不会改变宿主管理的已安装插件副本。部署插件更新时，请运行重载脚本，
而不是直接执行 `plugin install --force`：

```bash
scripts/reload-channel-plugin.sh
```

热重载只绑定一次频道端口且不会重试，因此旧实例可能仍占用端口，新实例却启动失败。
此时 CLI 仍打印成功、旧 socket 继续响应，但新代码从未生效。脚本会比较重载前后的
监听 socket inode，等待旧 socket 释放端口、重试安装，必要时可重启宿主服务释放端口：

```bash
scripts/reload-channel-plugin.sh --restart   # 回退到重启 QwenPaw
scripts/reload-channel-plugin.sh --help      # 全部选项与环境变量
```

### 构建并加载扩展

在 `page-assist/` 中安装依赖并构建 Chrome 包，然后在浏览器的扩展页面加载已解压扩展：

```bash
bun install
bun run build:chrome
```

产物位于 `.output/chrome-mv3/`。

## 分支与发布

`main` 是开发主线，其 `west.yml` 跟踪各项目的活跃开发引用：Page Assist 跟踪
`feat/qwenpaw-remote-channel`，插件跟踪 `main`，QwenPaw 固定在发布 tag `v2.3.1.post1`。
`west update` 会直接检出这些分支，因此请先在项目仓库提交并推送，再更新清单。

版本号在独立的发布分支上产生，而不是在 `main` 上改 revision：

1. 从已验证的 `main` 提交创建 `release/vX.Y.Z`。
2. 在该分支把 `west.yml` 中每个 project 固定到可从远程获取的发布 tag 或提交，
   并在下方「发布基线」中列出 tag 与提交哈希。
3. 为该分支打 `vX.Y.Z` tag，推送分支和 tag。
4. `main` 保持跟踪开发引用。

复现某个发布组合时，在本仓库检出对应 tag 后运行 `west update`，
各项目会以 detached HEAD 检出固定提交。

## 发布基线

tag `v0.1.3` 是当前发布组合。它位于 `release/v0.1.3` 分支，该分支的 `west.yml`
把每个 project 固定到 tag；`main` 继续跟踪开发引用：

- QwenPaw `v2.2.2.post1`，提交 `b6715daabaa4f966626317452980fb84b8be9ab9`
- Page Assist Fork tag `agent-usage-v0.1.3`，提交
  `c1922c15c685db8a002db54a2ac633a1a3409f6c`
- 插件 tag `qwenpaw-channel-page-assist-v0.1.3`，提交
  `79245326a166ef3e814562329f31f37959e291c4`

v0.1.3 把回复媒体转正：Agent 发回的图片可在侧栏预览，图片与文件都带保留原始文件名的
下载入口，依赖新增的可选 `media` 能力与带 Bearer 鉴权的 `GET /media/:id` 路由。
它也是首个宿主与 `main` 所跟踪版本不同的组合：发布固定 `v2.2.2.post1`，而 `main`
已推进到 `v2.3.1.post1`；插件清单声明的 `qwenpaw_version` 下界为 `2.2.2`（含）、
上界为 `2.4.0`（不含），使同一插件在两个宿主上都能加载。运行该组合时检出
`v0.1.3` tag 再执行 `west update`；预编译产物见上文「预编译下载」。

tag `v0.1.2` 把 v0.1.1 之后的开发转正：图片／文件／网页截图附件（含超上限阶梯压缩与
中继 413 压缩重试）、浏览器内审批（输入框审批按钮气泡、完整显示、5 秒轮询对账）、
语音听写、TTS 朗读、快捷 Prompt 插入，以及提交不再清空重建消息列表的滚动修复。

- QwenPaw `v2.2.2.post1`，提交 `b6715daabaa4f966626317452980fb84b8be9ab9`
- Page Assist Fork tag `agent-usage-v0.1.2`，提交
  `afe8aa741a6420b8262904917820b87c668ffb1e`
- 插件 tag `qwenpaw-channel-page-assist-v0.1.2`，提交
  `6d08babef62e9d8c3ab5d05550924f1c71aa1d28`

**尚未纳入任何 tag：** QwenPaw `v2.3.1.post1` 宿主基线，以及第二个宿主——OpenClaw
Gateway 源码参考与其 `openclaw-channel-page-assist` 频道插件。在 `main` 上执行
`west update` 已经会检出它们，插件测试也在 `v2.3.1.post1` 上通过，但没有任何发布 tag
固定它们，因此已打 tag 的组合仍然只复现上文那套纯 QwenPaw 组合。发布下一个组合时，
需要固定该组合实际验证所用的宿主版本，并给 OpenClaw 插件一个自己的版本号：它的
`package.json` 仍是 `0.1.0`，这也正是它没有进入 v0.1.3 清单的原因。

tag `v0.1.1` 是发布分支流程产出的首个组合：侧栏回复用配置的 Agent 名称标识，
不再使用固定标签。

- QwenPaw `v2.2.2.post1`，提交 `b6715daabaa4f966626317452980fb84b8be9ab9`
- Page Assist Fork tag `agent-usage-v0.1.1`，提交
  `5a384102379caf2beff86400140c0217fa813920`
- 插件 tag `qwenpaw-channel-page-assist-v0.1.1`，提交
  `fe06550af6c269fbcd15700321ff8747a879b60c`

tag `v0.1.0` 记录首个发布组合。它早于发布分支流程，因此仅由该 tag 标识：

- QwenPaw `v2.2.2.post1`，提交 `b6715daabaa4f966626317452980fb84b8be9ab9`
- Page Assist Fork tag `remote-agent-preview-1`，提交 `c9eddc0d236bc58944bb0613ec317dd12d548bf1`，
  基于上游 `v1.5.88`（`ad6ef90a9b4b860bbdfc81ee82111c8e04502c65`）
- 插件 tag `remote-agent-preview-1`，提交 `093c3b0a521313efa422dda84b1763219a5ced54`

发布组合使用 tag 标识各组件，提交哈希用于精确核对。Page Assist 使用 Fork 地址，
使已打 tag 的远程传输和界面改动可复现。共享或发布工作区之前，确保每个 tag
和提交都能从对应远程获取。

## 开发职责边界

- 频道行为只在 `qwenpaw-channel-page-assist/` 实现，安装到 pip 发布版 QwenPaw 环境；不修改宿主核心，不在浏览器与 QwenPaw 之间添加独立中继服务。
- 浏览器界面、网页快照和远程传输只在 `page-assist/` 实现。
- 跨仓库开发前，先在 `contracts/` 定义共享 HTTP 和 SSE 行为。
- 工作区编排、跨仓库测试和组合发布由本仓库负责。
- 凭据、真实用户数据和生成的构建产物不得提交到 Git。

## 测试与验证

开发时在开发环境安装插件仓库的 `requirements-dev.txt`。
从工作区根目录验证已安装的发布版，不注入源码路径：

```bash
env -u PYTHONPATH .venv/bin/python -m pytest -q \
  qwenpaw-channel-page-assist/tests/test_channel.py
cd page-assist
node tests/qwenpaw-channel-browser.mjs
```

浏览器回归需要已构建的扩展和 Page Assist 测试依赖。
`QWENPAW_TEST_PYTHON` 可指定测试解释器，`QWENPAW_CHANNEL_DIR` 可指定插件仓库路径。

OpenClaw 宿主用同样方式验证，前提是已有一个加载了该插件的运行中 Gateway：

```bash
OPENCLAW_CONFIG=/path/to/openclaw.json \
TOOL_PROBE=/path/to/tool-probe.json \
node integration/scripts/openclaw-channel-browser.mjs
```

`OPENCLAW_CONFIG` 指定被测 Gateway（可用 `PAGE_ASSIST_SERVICE` 与 `PAGE_ASSIST_TOKEN`
覆盖）；需要验证审批链路时，`TOOL_PROBE` 指向 provider 的 tool-probe 文件。脚本把已构建的
扩展加载进 Chromium 系浏览器并端到端驱动侧栏：capabilities、Agent 列表、一次提问与回复，
以及一个在侧栏内批准、且执行输出回到转录中的受限命令。

## 更多文档

- 完整产品设计与实施计划：[简体中文](docs/design.zh-CN.md) · [English](docs/design.md)
- 工作区架构与协作流程：[简体中文](docs/architecture.zh-CN.md) · [English](docs/architecture.md)
- 共享 API 契约：[简体中文](contracts/README.zh-CN.md) · [English](contracts/README.md)

第一版采用单 Agent 频道插件及进程内专用监听端口，复杂恢复和审批卡片延期；
该阶段对原设计的调整以[基础频道契约](contracts/README.zh-CN.md#第一版基础频道-profile)为准。

## 文档语言政策

本集成仓库中的每个 Markdown 文档都必须有中文和英文两个版本，内容保持同步，并在
两个文件顶部附近互相添加语言链接。目录入口页使用 `README.md` / `README.zh-CN.md`，
其他文档使用 `name.md` / `name.zh-CN.md`。代码、标识符、命令和协议字段名在翻译中
保持不变。

## 许可

本仓库采用 [Apache License 2.0](LICENSE)。

本项目是独立的社区集成，与 Page Assist、QwenPaw 项目无隶属关系，也未获其背书。
上游组件保留各自许可：Page Assist Fork 仍为 MIT，QwenPaw 为 Apache-2.0，
Fork 内置的 QwenPaw 爪子图标保留其 Apache-2.0 声明。
