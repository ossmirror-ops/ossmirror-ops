<div align="center">

# 你好，我是 David Martinez (`@ossmirror-ops`)

<p>基础设施工程师 &amp; 开源软件镜像站维护者 · 美国洛杉矶</p>

<p>
<a href="https://ossmirror.org"><img src="https://img.shields.io/badge/OSSMirror-ossmirror.org-0ea5e9?style=flat-square" alt="OSSMirror"></a>
<a href="https://ossmirror.org/status/"><img src="https://img.shields.io/badge/实时镜像-62%20路主流上游-10b981?style=flat-square" alt="Mirrors"></a>
<a href="https://ossmirror.org/help/"><img src="https://img.shields.io/badge/传输协议-双栈%20IPv6%20%7C%20TLS%201.3%20%7C%20HTTP%2F2-6366f1?style=flat-square" alt="Transport"></a>
</p>

<p><a href="README.md">English</a> · <strong>简体中文</strong></p>

</div>

---

### OSSMirror 镜像站架构（`lax-01`）

- **公网入口**：[`https://ossmirror.org`](https://ossmirror.org) · 美西洛杉矶节点（`lax-01`）
- **收录覆盖**：62 路实时缓存镜像，覆盖主流 Linux 发行版（`Debian`、`Ubuntu`、`Alpine`、`Arch`、`Fedora`、`Rocky`、`AlmaLinux`、`FreeBSD`、`OpenBSD`）与开发者生态（`PyPI`、`crates.io`、`rustup`、`GoProxy`、`Node.js`、`Docker CE`、`Kubernetes`、`Conda`、`CTAN`、`CRAN`）
- **核心特性**：Nginx LRU 磁盘缓存池、每小时并发上游探测、`tunasync.json` 元数据接口、带校验清单的静态二进制归档（`/downloads/` + `/SHA256SUMS.txt`）与全站零闪烁中英双语帮助文档（`/help/`）

---

### 精选开源项目

| 项目 | 定位 | 技术栈 |
|---|---|---|
| [**CodeLens**](https://github.com/ossmirror-ops/CodeLens) | 面向 Claude Code 的代码库分析、任务规划与自动化文档 MCP 服务器 | Python · MCP |
| [**AutoAuthInstall**](https://github.com/ossmirror-ops/AutoAuthInstall) | 轻量级 macOS 应用安装与授权 PyQt 图形化助手 | Python · PyQt |
| [**Subtitle-Translation-Tools**](https://github.com/ossmirror-ops/Subtitle-Translation-Tools) | 基于 FastAPI 的 SRT 字幕并发翻译、两阶段润色与本地转写工作台 | Python · FastAPI |
| [**AIconPack**](https://github.com/ossmirror-ops/AIconPack) | 跨平台 AI 图标生成、批量图像处理与 PyInstaller 打包工具箱 | Python · CLI |

---

### 技术方向

`Linux 网络` · `Nginx 与反向代理` · `Docker 与自建运维` · `Rust / Tauri` · `Python / FastAPI` · `TypeScript / React` · `开源镜像运维`

---

### 联系与安全

- **镜像官网**：[ossmirror.org](https://ossmirror.org)
- **运维联络**：`mirror-ops@ossmirror.org`
- **安全披露**：`security@ossmirror.org`（[`security.txt`](https://ossmirror.org/.well-known/security.txt)）
