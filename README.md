### Hi, I'm David Martinez (`@ossmirror-ops`)

Infrastructure engineer and open-source software mirror operator based in the United States. I maintain **[OSSMirror](https://ossmirror.org)** and build developer tooling across Linux networking, desktop applications, and AI-assisted workflows.

---

#### OSSMirror Infrastructure (`lax-01`)

[![OSSMirror](https://img.shields.io/badge/OSSMirror-ossmirror.org-0ea5e9?style=flat-square)](https://ossmirror.org)
[![Mirrors](https://img.shields.io/badge/Live%20Mirrors-62%20Upstreams-10b981?style=flat-square)](https://ossmirror.org/status/)
[![Protocol](https://img.shields.io/badge/Transport-Dual--Stack%20IPv6%20%7C%20TLS%201.3%20%7C%20HTTP%2F2-6366f1?style=flat-square)](https://ossmirror.org/help/)

- **Public Endpoint**: [`https://ossmirror.org`](https://ossmirror.org) · US-West Los Angeles (`lax-01`)
- **Coverage**: 62 live caching mirrors spanning Linux distributions (`Debian`, `Ubuntu`, `Alpine`, `Arch`, `Fedora`, `Rocky`, `AlmaLinux`, `FreeBSD`, `OpenBSD`) and developer ecosystems (`PyPI`, `crates.io`, `rustup`, `GoProxy`, `Node.js`, `Docker CE`, `Kubernetes`, `Homebrew`, `Conda`, `CTAN`, `CRAN`)
- **Architecture**: Nginx LRU disk cache pool with automated hourly upstream health probes, `tunasync.json` metadata API, verified static binary releases (`/downloads/` + `/SHA256SUMS.txt`), and zero-FOUC bilingual documentation (`/help/`)

---

#### Selected Open-Source Projects

| Project | Focus | Stack |
|---|---|---|
| [**CodeLens**](https://github.com/ossmirror-ops/CodeLens) | Codebase analysis, task planning & automated doc verification MCP server for Claude Code | TypeScript · MCP |
| [**AutoAuthInstall**](https://github.com/ossmirror-ops/AutoAuthInstall) | Lightweight macOS installation assistant with streamlined GUI authorization | Swift · macOS |
| [**Subtitle-Translation-Tools**](https://github.com/ossmirror-ops/Subtitle-Translation-Tools) | SRT subtitle translation, polishing & local transcription pipeline with concurrent LLM support | Python · FastAPI |
| [**AIconPack**](https://github.com/ossmirror-ops/AIconPack) | Cross-platform AI-assisted icon generation and desktop packaging toolkit | Python · CLI |

---

#### Technical Focus

`Linux Networking` · `Nginx & Reverse Proxies` · `Docker & Self-Hosting` · `Rust / Tauri` · `Python / FastAPI` · `TypeScript / React` · `Automated Mirror Operations`

---

#### Contact

- **Website**: [ossmirror.org](https://ossmirror.org)
- **Operations**: `mirror-ops@ossmirror.org`
- **Security**: `security@ossmirror.org` ([`security.txt`](https://ossmirror.org/.well-known/security.txt))
