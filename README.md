<div align="center">

<a href="https://ossmirror.org">
  <img src="./assets/hero-banner.svg" alt="David Martinez — @ossmirror-ops" width="100%" />
</a>

<br/>

[![Website](https://img.shields.io/badge/OSSMirror-ossmirror.org-0ea5e9?style=for-the-badge&logo=cloudflare&logoColor=white)](https://ossmirror.org)
[![Status](https://img.shields.io/badge/Mirrors-62%20Active-10b981?style=for-the-badge&logo=statuspage&logoColor=white)](https://ossmirror.org/tunasync.json)
[![Docs](https://img.shields.io/badge/Mirror%20Help-Bilingual%20Docs-6366f1?style=for-the-badge&logo=readthedocs&logoColor=white)](https://ossmirror.org/help/)
[![Language](https://img.shields.io/badge/中文版-README.zh--CN.md-1e293b?style=for-the-badge)](./README.zh-CN.md)

</div>

---

### 🌐 OSSMirror Infrastructure (`lax-01`)

I design, operate, and maintain [**OSSMirror**](https://ossmirror.org) — a US-West (Los Angeles) open-source caching mirror and developer infrastructure stack built for speed, reliability, and clean observability.

<div align="center">
  <img src="./assets/arch-diagram.svg" alt="OSSMirror LAX-01 Architecture" width="100%" />
</div>

- **62 Live Caching Mirrors**: Linux distributions (`Debian`, `Ubuntu`, `Alpine`, `Arch`, `Fedora`, `Rocky`, `AlmaLinux`, `FreeBSD`, `OpenBSD`) and package ecosystems (`PyPI`, `crates.io`, `rustup`, `GoProxy`, `Node.js`, `Docker CE`, `Kubernetes`, `Conda`, `CTAN`, `CRAN`).
- **Systems & Observability**: High-efficiency Rust (`Axum` + `Tokio` + `SQLite` + `mmap`) telemetry daemons, hourly upstream health probes, `tunasync.json` metadata API, verified binary archive (`/downloads/` + `/SHA256SUMS.txt`), and zero-FOUC bilingual documentation (`/help/`).

---

### 🚀 Featured Open-Source Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/CodeLens">🔍 CodeLens</a></h4>
      <p>Codebase analysis, structured task planning, and automated documentation MCP server built for Claude Code workflows.</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/MCP-Server-0ea5e9?style=flat-square" alt="MCP" />
      <img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/AutoAuthInstall">🍎 AutoAuthInstall</a></h4>
      <p>Lightweight macOS package installation &amp; authorization assistant with a streamlined native-feeling PyQt desktop interface.</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white" alt="macOS" />
      <img src="https://img.shields.io/badge/PyQt-41CD52?style=flat-square&logo=qt&logoColor=white" alt="PyQt" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/Subtitle-Translation-Tools">🎬 Subtitle-Translation-Tools</a></h4>
      <p>FastAPI-powered SRT subtitle translation, two-stage LLM polishing, and local audio transcription pipeline.</p>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Pipeline-SRT%20%2F%20LLM-6366f1?style=flat-square" alt="Pipeline" />
      <img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/ossmirror-ops/AIconPack">🎨 AIconPack</a></h4>
      <p>Cross-platform AI icon generation, automated multi-size image processing, and PyInstaller desktop packaging toolkit.</p>
      <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
      <img src="https://img.shields.io/badge/CLI-Toolkit-f97316?style=flat-square" alt="CLI" />
      <img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT" />
    </td>
  </tr>
</table>

---

### 🛠️ Engineering Stack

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

### 📫 Contact & Security

- **Website**: [https://ossmirror.org](https://ossmirror.org)
- **Operations**: `mirror-ops@ossmirror.org`
- **Security**: `security@ossmirror.org` ([`security.txt`](https://ossmirror.org/.well-known/security.txt))
