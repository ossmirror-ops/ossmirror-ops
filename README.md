<div align="center">

# Hi, I'm David Martinez (`@ossmirror-ops`)

<p>Infrastructure Engineer &amp; Open-Source Mirror Operator · Los Angeles, US</p>

<p>
<a href="https://ossmirror.org"><img src="https://img.shields.io/badge/OSSMirror-ossmirror.org-0ea5e9?style=flat-square" alt="OSSMirror"></a>
<a href="https://ossmirror.org/status/"><img src="https://img.shields.io/badge/Live%20Mirrors-62%20Upstreams-10b981?style=flat-square" alt="Mirrors"></a>
<a href="https://ossmirror.org/help/"><img src="https://img.shields.io/badge/Transport-Dual--Stack%20IPv6%20%7C%20TLS%201.3%20%7C%20HTTP%2F2-6366f1?style=flat-square" alt="Transport"></a>
</p>

<p><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

</div>

---

### OSSMirror Infrastructure (`lax-01`)

- **Public Endpoint**: [`https://ossmirror.org`](https://ossmirror.org) · US-West Los Angeles (`lax-01`)
- **Mirror Coverage**: 62 live caching mirrors spanning Linux distributions (`Debian`, `Ubuntu`, `Alpine`, `Arch`, `Fedora`, `Rocky`, `AlmaLinux`, `FreeBSD`, `OpenBSD`) and developer ecosystems (`PyPI`, `crates.io`, `rustup`, `GoProxy`, `Node.js`, `Docker CE`, `Kubernetes`, `Conda`, `CTAN`, `CRAN`)
- **Engineering Stack**: Nginx LRU disk cache pool, automated hourly upstream health probes, `tunasync.json` metadata API, verified binary archive (`/downloads/` + `/SHA256SUMS.txt`), and zero-FOUC bilingual documentation (`/help/`)

---

### Selected Open-Source Projects

| Project | Focus | Stack |
|---|---|---|
| [**CodeLens**](https://github.com/ossmirror-ops/CodeLens) | Codebase analysis, task planning &amp; automated documentation MCP server for Claude Code | Python · MCP |
| [**AutoAuthInstall**](https://github.com/ossmirror-ops/AutoAuthInstall) | Lightweight macOS installation assistant with a clean PyQt GUI | Python · PyQt |
| [**Subtitle-Translation-Tools**](https://github.com/ossmirror-ops/Subtitle-Translation-Tools) | FastAPI SRT subtitle translation, two-stage polishing &amp; local transcription pipeline | Python · FastAPI |
| [**AIconPack**](https://github.com/ossmirror-ops/AIconPack) | Cross-platform AI icon generation, image processing &amp; PyInstaller packaging toolkit | Python · CLI |

---

### Technical Focus

`Linux Networking` · `Nginx & Reverse Proxies` · `Docker & Self-Hosting` · `Rust / Tauri` · `Python / FastAPI` · `TypeScript / React` · `Mirror Operations`

---

### Contact & Security

- **Website**: [ossmirror.org](https://ossmirror.org)
- **Operations**: `mirror-ops@ossmirror.org`
- **Security**: `security@ossmirror.org` ([`security.txt`](https://ossmirror.org/.well-known/security.txt))
