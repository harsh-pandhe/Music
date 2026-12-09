<div align="center">

# Aura Music — Self-Hosted Cross-Device Music Player

**Offline-first music player across Android, Desktop, and Web backed by your own always-on Linux home PC daemon.**

<p>
  <img src="https://img.shields.io/badge/Status-v1.0.9-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `Music`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `Music-core`.

## Overview

Aura Music: offline-first cross-device music player (Expo Android, Next.js web, desktop) backed by a personal Linux home-PC sync daemon. Public docs & changelog.

## Key Capabilities

- **Personal Cloud Without Subscriptions**: Your own home Linux PC manages downloads, library indexing, and cross-device sync.
- **Offline-First Playback**: Full local caching on Android with custom playlists, queue management, and Discord Rich Presence.
- **Cross-Device Continuity**: Consistent experience across Android mobile, desktop, and Next.js web.

## High-Level Architecture

```mermaid
flowchart LR
  PC["Home Linux PC Daemon (Library & Sync)"] --> Cloud["Firebase Sync Index"]
  Cloud --> Clients["Expo Android · Desktop · Next.js Web (Offline Cache)"]
```

## Technology Stack

| Component / Technology |
|---|
| `Expo / React Native` |
| `Next.js` |
| `Firebase` |
| `Linux Sync Daemon` |
| `Discord RPC` |

## Latest Updates

### v1.0.9 (2026-05-27)
- Redesigned mobile UI with gradients/glass styling, fixed Settings crash, added long-press playlist creation, and live downloads triage.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
