# zhaojiale2021.github.io

[![CI](https://github.com/zhaojiale2021/zhaojiale2021.github.io/actions/workflows/ci.yml/badge.svg)](https://github.com/zhaojiale2021/zhaojiale2021.github.io/actions/workflows/ci.yml)
[![同步仓库缓存](https://github.com/zhaojiale2021/zhaojiale2021.github.io/actions/workflows/sync-repos.yml/badge.svg)](https://github.com/zhaojiale2021/zhaojiale2021.github.io/actions/workflows/sync-repos.yml)
[![Lighthouse](https://github.com/zhaojiale2021/zhaojiale2021.github.io/actions/workflows/lighthouse.yml/badge.svg)](https://github.com/zhaojiale2021/zhaojiale2021.github.io/actions/workflows/lighthouse.yml)

Alan Zhao 的个人主页 —— 嵌入式 / 汽车电子工程师（AUTOSAR · CAN/CANFD · DoIP · 域控制器底软）。

单文件静态页面，没有构建步骤：push 到 `main` 就由 GitHub Pages 发布。

**线上地址：<https://zhaojiale2021.github.io/>**

## 页面内容

| 区块 | 内容 |
|---|---|
| 头图 / 导航 | 姓名、方向与 GitHub 入口；滚动后导航由透明切换为实底 |
| 关于我 | 三段式简介 + 通信协议栈 / 诊断与路由 / 平台与工具速览 |
| 公开项目 | 精选 CanVouch 和 USB2X，其余按最近更新排序；显示语言、话题、更新时间与 README 入口 |
| 职业经历 | 公司、岗位、方向和可公开的职责，不展开保密项目细节 |
| 侧栏 | 头像与数据概览、技术标签云、站点信息 |

另有浅色 / 深色主题切换、滚动收起导航、顶部阅读进度、返回顶部与入场动画，并遵循 `prefers-reduced-motion`。私有仓库不出现在页面上。

## 仓库结构

```
index.html                        # 页面全部内容：样式、结构、脚本都在这一个文件里
assets/hero-bg.jpg                # 桌面端头图
assets/hero-bg-mobile.webp        # AI 生成的手机端竖版头图
scripts/sync_repos.py             # 刷新 index.html 里的公开仓库数据（页面的唯一数据源）
.github/workflows/ci.yml          # HTML 结构 / 缓存 JSON / 死链检查
.github/workflows/sync-repos.yml  # 定时刷新内置缓存并提交
.github/workflows/lighthouse.yml  # Lighthouse 性能与无障碍审计
lychee.toml                       # 死链检查配置
lighthouserc.json                 # Lighthouse 审计与评分门槛
```

## 「公开项目」区块是怎么工作的

数据全部来自 `index.html` 里 `<script id="repo-data">` 的 JSON，**页面不请求 GitHub API**：

- 未认证的 GitHub API 限流是 60 次/小时、按出口 IP 共享，公司网络下很容易整体失败；
- 抓取器和无 JS 环境看不到运行时渲染的内容；
- 仓库列表变动很慢，为它付运行时成本不划算。

数据由 `scripts/sync_repos.py` 维护，公开项目区块底部和侧栏会标出「同步于 ……」：
展示时优先排列 `FEATURED_REPOS` 中的仓库，其余仓库按最近更新排序；数据仍剔除 fork、本仓库与账号 profile 仓库。

```bash
python scripts/sync_repos.py               # 拉取 GitHub 并写回 index.html
python scripts/sync_repos.py --check       # 离线校验数据格式（CI 用，不联网）
python scripts/sync_repos.py --check-live  # 联网比对数据与线上仓库，只报告不写回
```

脚本只写公开仓库——即使带上 `GITHUB_TOKEN`，私有仓库也不会被写进页面。

## 本地预览

没有构建步骤，直接打开 `index.html`，或起一个静态服务器：

```bash
python -m http.server 8000    # 访问 http://localhost:8000
```

## CI

| Workflow | 触发 | 做什么 |
|---|---|---|
| `ci.yml` | push / PR / 手动 | `html-validate` 校验页面结构；校验内置数据 JSON 的字段、排序与 `synced_at` 格式；`lychee` 检查死链 |
| `sync-repos.yml` | 每周一 + 手动 | 拉取公开仓库刷新页面内置数据并提交（Pages 随之重新发布） |
| `lighthouse.yml` | push / PR / 手动 | LHCI 起本地静态服务器跑审计：无障碍 ≥ 0.9 为门槛，性能 / 最佳实践 / SEO 只给提示 |

`localhost` 预览地址在 `lychee.toml` 里被排除；页面不再展示私有仓库。

`synced_at` 每次同步都会更新，因此每周都会产生一次提交——这同时避免了公共仓库闲置 60 天后，GitHub 自动停掉定时 workflow。

## 相关仓库

| 仓库 | 说明 |
|---|---|
| [CanVouch](https://github.com/zhaojiale2021/canvouch) | DBC 感知的 CAN 总线 CRC / Rolling Counter 校验工具，支持 E2E Profile 5 与 Profile 1/1A，解析 BLF / ASC / MF4 / TRC 并生成 HTML 报告 |
| [USB2X](https://github.com/zhaojiale2021/USB2X) | 基于 STM32F072 的 USB 转 CAN 适配器固件，兼容 PEAK PCAN-USB 协议，CMake / xmake 双构建、五种板型 |
| [omniview](https://github.com/zhaojiale2021/omniview) | Rust 桌面视频播放器，支持 360° 全景视频（ffmpeg-next + wgpu + egui） |
| [autosar-busmirror-dissector](https://github.com/zhaojiale2021/autosar-busmirror-dissector) | AUTOSAR BusMirror 协议的 Wireshark Lua dissector + 测试报文生成器 |
| [vscode-agent-sdk-update](https://github.com/zhaojiale2021/vscode-agent-sdk-update) | 预置 VS Code / Insiders 的 agent-host SDK 缓存，没有 Copilot 订阅也能用本地 agent |
| [memory-sync](https://github.com/zhaojiale2021/memory-sync) | 通过 Git 在 Claude Code 工作区与多台机器之间同步 Agent Memory |

## 说明

页面上展示的客户 / 项目信息已做泛化处理。
