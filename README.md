<div align="center">

# Aura Music — Self-Hosted Cross-Device Music Player

**Offline-first music player across Android, Desktop, and Web backed by your own always-on Linux home PC daemon.**

<p>
  <img src="https://img.shields.io/badge/Domain-Self--Hosted_Media-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-v1.0.9-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `Music`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `Music-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Streaming subscriptions lock your playlists behind recurring fees, remove tracks silently, and struggle with offline reliability—while self-hosted music tools often feel clunky on mobile.

### The Solution
**Aura Music (`v1.0.9`)** turns a single always-on home Linux PC into your personal music cloud—syncing playlists and cached audio seamlessly across **Android (Expo)**, **Desktop**, and **Next.js Web** with Firebase sync indexing, Discord Rich Presence, and full offline playback.

### Key Capabilities
- **Personal Cloud Without Subscriptions**: Your own home Linux PC manages downloads, library indexing, and cross-device sync.
- **Offline-First Playback**: Full local caching on Android with custom playlists, queue management, and Discord Rich Presence.
- **Cross-Device Continuity**: Consistent experience across Android mobile, desktop, and Next.js web.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Current Version** | `v1.0.9` | Bold glassmorphic UI redesign, live downloads triage, and playlist management |
| **Platforms** | `Android · Desktop · Web` | Unified library across Expo mobile, desktop, and Next.js |
| **Backend Cost** | `₹0 (Your Home Linux PC)` | Personal sync daemon manages downloads and metadata locally |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  PC["Home Linux PC Daemon (Library & Sync)"] --> Cloud["Firebase Sync Index"]
  Cloud --> Clients["Expo Android · Desktop · Next.js Web (Offline Cache)"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Mobile as Expo Android / Web Client
  participant Index as Firebase Sync Index
  participant PC as Always-On Linux Home PC Daemon
  Mobile->>Index: Like track or create playlist
  PC->>Index: Watch playlist & queue changes
  PC->>PC: Download & normalize audio locally
  PC-->>Mobile: Sync audio for offline mobile playback
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Queued: Track Added on Mobile/Web
  Queued --> Downloading: Home PC Daemon Triage
  Downloading --> CachedLocal: Transferred to Device
  CachedLocal --> PlayingOffline: Zero-Connectivity Playback
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Home Linux Daemon** | Library & Sync Engine | Handles media ingestion, metadata indexing, and Discord RPC status. |
| **Expo Android Player** | Offline-First Mobile | Caches liked songs/playlists locally with glassmorphic player UI and queue triage. |
| **Next.js Web & Sync Index** | Firebase Index | Lightweight metadata sync across devices without hosting media in expensive cloud buckets. |

### Technology Stack
`Expo / React Native` `Next.js` `Firebase` `Linux Sync Daemon` `Discord RPC`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **v1.0.9 Glass UI & Downloads Triage** | `Completed` | Long-press add-to-playlist, live queue triage, Settings hardening, and Discord RPC. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Created public release-notes and documentation portal; private codebase continues in `Music-core`.

### v1.0.9 (2026-05-27)
- Redesigned mobile UI with gradients/glass styling, fixed Settings crash, added long-press playlist creation, and live downloads triage.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>Can I listen without internet on my phone?</strong></summary>

Yes — Aura Music is offline-first and caches playlists directly on your Android device.

</details>

<details>
<summary><strong>Where is the private source repo?</strong></summary>

Maintained privately in `Music-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

