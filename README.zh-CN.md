<div align="center">

<a href="https://ossmirror.org">
  <img src="./assets/hero-banner.svg" alt="David Martinez — @ossmirror-ops" width="100%" />
</a>

<br/>

[![Website](https://img.shields.io/badge/OSSMirror-ossmirror.org-0ea5e9?style=for-the-badge&logo=cloudflare&logoColor=white)](https://ossmirror.org)
[![Status](https://img.shields.io/badge/在线镜像-62%20路-10b981?style=for-the-badge&logo=statuspage&logoColor=white)](https://ossmirror.org/tunasync.json)
[![Docs](https://img.shields.io/badge/使用帮助-中英双语文档-6366f1?style=for-the-badge&logo=readthedocs&logoColor=white)](https://ossmirror.org/help/)
[![Language](https://img.shields.io/badge/English-README.md-1e293b?style=for-the-badge)](./README.md)

</div>

---

### 🌐 OSSMirror 开源镜像基础设施（`lax-01`）

负责设计、建设与长期运维 [**OSSMirror**](https://ossmirror.org) —— 部署于美国洛杉矶节点的高性能开源缓存镜像站与基础设施体系。

<div align="center">
  <img src="./assets/arch-diagram.svg" alt="OSSMirror LAX-01 节点架构" width="100%" />
</div>

- **62 路在线缓存镜像**：覆盖主流 Linux 发行版（`Debian`、`Ubuntu`、`Alpine`、`Arch`、`Fedora`、`Rocky`、`AlmaLinux`、`FreeBSD`、`OpenBSD`）与开发生态（`PyPI`、`crates.io`、`rustup`、`GoProxy`、`Node.js`、`Docker CE`、`Kubernetes`、`Conda`、`CTAN`、`CRAN`）。
- **底层与可观测性**：基于 Rust（`Axum` + `Tokio` + `SQLite` + `mmap`）自研低内存监控与流量分析服务，配合每小时上游健康探针、`tunasync.json` 状态接口、校验归档（`/downloads/` + `/SHA256SUMS.txt`）与零闪烁中英双语帮助文档（`/help/`）。

---

### 🚀 精选开源项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/CodeLens">🔍 CodeLens</a></h4>
      <p>面向 Claude Code 工作流的代码库分析、结构化任务规划与自动化文档生成 MCP 服务器。</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/MCP-Server-0ea5e9?style=flat-square" alt="MCP" />
      <img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/AutoAuthInstall">🍎 AutoAuthInstall</a></h4>
      <p>轻量级 macOS 安装与授权辅助工具，提供简洁流畅的 PyQt 桌面界面。</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
      <img src="https://img.shields.io/badge/PyQt-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/Subtitle-Translation-Tools">🎬 Subtitle-Translation-Tools</a></h4>
      <p>基于 FastAPI 的 SRT 字幕翻译、两阶段润色与本地语音转写流水线工具。</p>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Pipeline-SRT%20%2F%20LLM-6366f1?style=flat-square" alt="Pipeline" />
      <img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/AIconPack">🎨 AIconPack</a></h4>
      <p>跨平台 AI 图标生成、多尺寸自动切图处理与 PyInstaller 桌面打包工具集。</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/CLI-Toolkit-f97316?style=flat-square" alt="CLI" />
      <img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT" />
    </td>
  </tr>
</table>

---

### 🛠️ 技术栈

<div align="center">

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Tokio](https://img.shields.io/badge/Axum%20%2F%20Tokio-1e293b?style=for-the-badge&logo=rust&logoColor=fb923c)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=for-the-badge&logo=tauri&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

</div>

---

### 📫 联系与安全响应

- **官方网站**：[https://ossmirror.org](https://ossmirror.org)
- **运维联系**：`mirror-ops@ossmirror.org`
- **安全披露**：`security@ossmirror.org`（[`security.txt`](https://ossmirror.org/.well-known/security.txt)）
