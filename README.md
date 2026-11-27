# Muhammad Umar Javed

Software & AI Systems Engineer focused on lightweight Windows desktop utilities, hardware telemetry protocols, and production AI automation pipelines.

![Open to Remote Roles](https://img.shields.io/badge/Status-Open%20to%20Remote%20Roles-22C55E?style=flat-square)
![Location](https://img.shields.io/badge/Location-Lahore%2C%20Pakistan-0F172A?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Python%20%7C%20Windows%20%7C%20AI%20Systems-38BDF8?style=flat-square)

---

## Flagship Open-Source Project

### [CoolerPulse](https://github.com/umerjuttx/CoolerPulse)

[![Release](https://img.shields.io/github/v/release/umerjuttx/CoolerPulse?style=flat-square&color=38BDF8&label=Release)](https://github.com/umerjuttx/CoolerPulse/releases/latest)
[![Windows Build CI](https://img.shields.io/github/actions/workflow/status/umerjuttx/CoolerPulse/release.yml?style=flat-square&label=Windows%20CI)](https://github.com/umerjuttx/CoolerPulse/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-38BDF8?style=flat-square)](https://github.com/umerjuttx/CoolerPulse/blob/main/LICENSE)

Lightweight Windows hardware telemetry monitor and real-time USB-HID LCD controller for `VID:0x5131 / PID:0x2007` digital AIO liquid coolers (Thunder AIO, Gamemax Iceburg Digital, Jonsbo TH-240/360).

- **Reverse-Engineered USB-HID Protocol:** 65-byte `0x5131:0x2007` report framing with strict `usage_page=0xFF00` isolation, built-in LCD calibrator, sleep/wake handle recovery, and a hardware write kill-switch.
- **Low-Memory Win32 Architecture:** ~14 MB System Tray footprint achieved by suspending dashboard redraws and trimming unused UI working-set memory via Win32 APIs, with zero kernel drivers and zero `.NET PerformanceCounter` overhead.
- **Tested & Reproducible Delivery:** Automated `pytest` verification suite covering packet framing, safety locks, and telemetry fallbacks, paired with a GitHub Actions `windows-latest` CI/CD workflow producing standalone `CoolerPulse.exe` binaries and `SHA256SUMS.txt` manifests.

---

## Core Engineering Domains

| Domain | Stack & Capabilities |
| --- | --- |
| **Systems & Desktop Engineering** | Python, Win32 APIs (`ctypes`, Registry, Named Mutexes), USB-HID Device Protocols, PyInstaller Standalone Packaging, Low-Memory Architecture |
| **AI Engineering & Automation** | Multi-Agent Workflows, LLM APIs & Tool Orchestration, Automated Media/Video Clipping Pipelines, Local & Cloud Inference |
| **Web & Cloud Infrastructure** | Full-Stack TypeScript / Next.js, Supabase, Vercel, PostgreSQL, REST APIs, GitHub Actions CI/CD |

---

## GitHub Activity & Languages

<p align="left">
  <img height="150" src="https://github-readme-stats.vercel.app/api?username=umerjuttx&show_icons=true&hide_border=true&bg_color=00000000&title_color=38BDF8&text_color=8B949E&icon_color=38BDF8" alt="GitHub Stats for umerjuttx" />
  <img height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=umerjuttx&layout=compact&hide_border=true&bg_color=00000000&title_color=38BDF8&text_color=8B949E" alt="Top Languages for umerjuttx" />
</p>

---

## Collaboration & Contact

- **Hardware Protocol Contributions:** Have an unsupported `VID:PID` AIO cooler LCD? Open a [Hardware Support Request](https://github.com/umerjuttx/CoolerPulse/issues/new?template=hardware_support.yml) in `CoolerPulse`.
- **Technical Collaborations & Remote Roles:** Open to remote Software & AI Systems Engineering opportunities and focused open-source collaborations — feel free to reach out via [CoolerPulse Issues / Discussions](https://github.com/umerjuttx/CoolerPulse/issues).
