# GitHub 技能厂 · 备用仓库清单

从两份「GitHub 前十大技能厂」清单合并去重后得到的 **14 个高星仓库**，已全部在 GitHub 上点赞（Star）收藏，随时可调用。

- 数据快照：2026-12-02
- 机器可读版本：[`repos.json`](./repos.json)（含 star 数、语言、许可证、更新时间）
- 采集口径：按 `owner/repo` 去重，星标以接口实时返回为准

---

## 一、本地 AI 三件套（断网可用）

| 仓库 | 星标 | 语言 | 干什么 |
|---|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | 188.8k | Go | 一行命令本地跑 Qwen / DeepSeek / Llama，自带 API，完全离线 |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160.0k | Svelte | 类 ChatGPT 网页界面，对接 Ollama，支持 RAG、函数调用、MCP 接入 |
| [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | 149.5k | Python | 节点式 AI 绘图工作流，Stable Diffusion 最强编排器 |

**玩法**：Ollama 起模型 → Open WebUI 做前端 → 接 MCP Server；ComfyUI 单机做图/视频流水线。三者拼起来就是一套完全私有、零 API 成本的 AI 工作站。

## 二、AI 能力组件

| 仓库 | 星标 | 语言 | 干什么 |
|---|---|---|---|
| [openai/whisper](https://github.com/openai/whisper) | 113.9k | Python | 多语种语音转文字，本地离线转写，可直接做会议记录/字幕 |
| [browser-use/browser-use](https://github.com/browser-use/browser-use) | 122.5k | Python | 让 AI 智能体直接操控浏览器：填表、爬页、跑网页任务 |

**玩法**：Whisper 封装成 MCP 语音工具；browser-use 封装成 MCP 浏览器工具，让本地模型具备"上网办事"的手脚。

## 三、后端与前端基座

| 仓库 | 星标 | 语言 | 干什么 |
|---|---|---|---|
| [appwrite/appwrite](https://github.com/appwrite/appwrite) | 58.7k | TypeScript | 自托管一站式后端：数据库、登录、存储、云函数，自带 API |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 120.0k | JavaScript | 浏览器 3D 渲染库，网页 3D 场景、数字沙盘、可视化 |

**玩法**：Appwrite 当小站/小程序后端与 MCP 数据源；three.js 做前端 3D 展示层。

## 四、生态与工程

| 仓库 | 星标 | 语言 | 干什么 |
|---|---|---|---|
| [godotengine/godot](https://github.com/godotengine/godot) | 121.3k | C++ | 免费开源 2D/3D 游戏引擎，MIT 协议，无版权分成 |
| [home-assistant/core](https://github.com/home-assistant/core) | 92.6k | Python | 开源智能家居中枢，本地自动化，接几千种设备 |
| [ohmyzsh/ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 191.0k | Shell | 终端增强框架，主题/插件/补全/语法高亮 |

## 五、资源索引库（找东西从这里开始）

| 仓库 | 星标 | 干什么 |
|---|---|---|
| [sindresorhus/awesome](https://github.com/sindresorhus/awesome) | 546.0k | 全领域优质开源项目/工具/教程的总索引 |
| [public-apis/public-apis](https://github.com/public-apis/public-apis) | 502.4k | 海量免费公开 API（天气、图片、翻译、新闻…） |
| [awesome-selfhosted/awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | 342.3k | 可自托管软件大全，私有化部署选型第一站 |
| [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | 566.8k | 从零手写 Git/Redis/Docker/浏览器，练工程内功 |

---

## 六、每日雷达（开源新项目追踪）

按固定主题每周/每日扫描 GitHub，筛掉蹭热度与停更项目，只留能直接用的。

- [radar/2026-12-02.md](radar/2026-12-02.md) — 第 2 版（10:10 刷新）：Codex/Claude Code 登录与多账号、自动剪辑、漫剧短剧全链路、电商自运营、内容矩阵与数字人口播
- [radar/latest.json](radar/latest.json) — 最新一期机器可读快照（含 star、语言、更新时间、主题标签）

扫描主题：AI 编程 CLI（Codex / Claude Code / 登录下载 / 多账号）、自动剪辑、字幕口播、数字人、漫剧短剧、批量出片、电商自运营、短视频矩阵分发。

---

## 组合路线（挑三条能直接落地的）

1. **私有 AI 工作台**：ollama + open-webui + whisper —— 本地模型、本地知识库、本地听写，不出网。
2. **AI 自动化办事**：ollama + browser-use —— 本地模型驱动浏览器跑重复流程（填表、抓数据、巡检页面）。
3. **零成本小产品后端**：appwrite + three.js + public-apis —— 后端托管、3D 展示、外部数据一次凑齐。

> 清单为公开可查信息，星标数会随时间变化，以仓库页面为准。
