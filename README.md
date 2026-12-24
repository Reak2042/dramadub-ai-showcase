# DramaDub AI

**Multi-Story Windows Desktop Dubbing, Viral Recap & Voiceover Studio (v1.4.2)**  
*Created by **THAVOREAK ENG***

> A fast, local-first Windows desktop studio built for drama recap creators, dubbing teams, and video producers — delivering bilingual **Khmer (`KM`)** and **English (`EN`)** dubbing, 5 specialized storytelling modes, concurrent multitasking batch queues, lossless storage optimization, and hardware-accelerated video production on consumer 8 GB+ NVIDIA RTX GPUs.

![DramaDub AI v1.4.2 — Batch Queue Studio](assets/hero_batch_queue.png)

---

## Five Specialized Studio Modes

DramaDub AI isolates every production workflow into its own dedicated mode with immutable per-job recipes, allowing creators to queue different formats side by side without settings colliding:

| Mode | Best For | Key Capabilities |
| :--- | :--- | :--- |
| **Dialogue Dub** | Multi-character drama episodes | Automatic vocal isolation, multi-tone per-line speaker gender classification, distinct cast voice assignment, and scene-synced pacing |
| **Direct Dub** | Fast single-voice dubbing | Streamlined single-narrator dubbing that preserves original episode timing and background atmosphere |
| **Story Recap** | Viral 3rd-person drama recaps | Punchy third-person narration, tight dead-air trimming, viral pacing presets, and smooth sidechain-ducked background music |
| **Actor POV Recap** | 1st-person protagonist recaps | First-person retrospective storytelling with automatic or manual protagonist gender routing and high-contrast hooks |
| **Voiceover Studio** | Screen recordings, explainers & demos | Observational commentary and keyframe-assisted voiceover creation with optional original audio balancing |

---

## Studio Workflow Highlights (v1.4.2)

- **Bilingual Khmer (`KM`) & English (`EN`) Parity**: Consistent voice routing, static subtitle typography, external-AI script & viral metadata round-tripping, and clean language-separated export folders (`Exports/<Story>/<KM|EN>/<Mode|Combined>/`).
- **Concurrent Multitasking Batch Queue**: Drop new episodes or entire folders mid-run, inspect scripts, switch already-prepared batches between single-voice and multi-tone automatic M/F detection in seconds without re-running transcription, and preview or remix completed videos while another episode renders in the background.
- **Interactive Script Review & Speaker Cast Control**: Edit individual lines with surgical single-line audio rebuilds, bulk copy/paste polished scripts with viral social metadata, review non-blocking `"Check Voice"` indicators that clear in one click on speaker swap, track 5-state progress across 50–100+ episode batches, and rescue silent speech gaps in one click.
- **Post-Export Quick Remix & Lossless Storage Optimization**: Fine-tune playback speed, original video audio (`0%–100%`), and background music balance in seconds without re-synthesizing voices — paired with automatic sub-second post-export Auto-FLAC audio compression, lossless disk deduplication for clean export mirrors, and non-blocking external-drive story archive/import transfers with live `%` progress and safe Cancel.
- **Seamless Episode Combiner & Live Preview**: Merge 2–50+ episodes with zero-drift transitions, subtitle-safe visual presets, and timed text/logo watermarks — with instant live frame/audio preview and parallel execution alongside the Batch Queue.
- **Clean-PC Commercial Installer**: Pre-bundled vocal isolation, pre-bundled CPU speaker gender classification, bundled static Khmer typography, commercial-safe synthetic factory voices, and hardware-bound licensing with a 7-day offline grace lease and 1-click self-service PC transfer.

![DramaDub AI v1.4.2 — Script Review & Speaker Cast](assets/script_review.png)

---

## Verified v1.4.2 Benchmarks & Quality Gates

Measured on Windows 11 (x64) with an 8 GB NVIDIA RTX 4060:

| Metric | Verified Result |
| :--- | :--- |
| **UI Click Responsiveness** | `74.4 ms` average (non-blocking main thread, zero `(Not Responding)` freezes) |
| **Live Mid-Render Queue Insertion** | `14.31 ms` to append & lock a new episode while a batch is actively rendering |
| **Timeline Speech Coverage** | `97%–100%` end-to-end episode narration & dialogue coverage |
| **CPU Speaker Gender Scoring** | `1.86 s/ep` steady-state multi-tone detection (`0 MiB` GPU VRAM overhead) |
| **Storage & Archive Performance** | Sub-second post-export Auto-FLAC + lossless disk deduplication + non-blocking external-drive archive transfers with live `%` progress & Cancel |
| **Hardware Video Encoding** | Visually-lossless hardware-accelerated encoding with automatic CPU fallback |
| **Automated Verification Suite** | `106` automated tests passing (`78` desktop + `28` license server, `0` failures) |
| **Global UI & Clipping Verification** | `291`-control UI audit across `1280×720` & `1536×864` (`0` dead, `0` clipped) |

---

## High-Level Engineering Architecture

- **Desktop Studio Interface**: Native Windows dark-mode desktop workspace engineered for multi-story batch production, responsive multitasking, and zero-freeze background I/O.
- **Local GPU Speech & Language Pipeline**: Isolated per-stage local GPU execution ensuring clean VRAM reset between stages on 8 GB RTX GPUs, paired with CPU-side multi-tone speaker analysis (`0 MiB` VRAM).
- **Hardware Media Processing Engine**: Visually-lossless GPU-accelerated video rendering, pre-normalized audio ducking, static Khmer & English subtitle burn-in, lossless audio stem archival, and zero-drift multi-clip combining.
- **Commercial Licensing & Distribution**: Hardware-bound cryptographic activation with offline grace lease verification, self-service device deactivation, and upgrade-safe clean-PC packaging.

![DramaDub AI v1.4.2 — About & License Controls](assets/about_v140.png)

---

## Product Demo

> **3-Minute Walkthrough Video:** *[Demo video link coming soon — covers Multi-Story Dashboard, 5-Mode Batch Queue, Script Review, Quick Remix, Lossless Storage Optimizer, and Live Combine Preview]*

---

## Commercial License & Notices

**Copyright (c) 2026 THAVOREAK ENG. All Rights Reserved.**

DramaDub AI is proprietary commercial software. This repository is a public product showcase only and does not distribute application source code or proprietary installer binaries.  
Third-party open-source components bundled in the Windows installer are acknowledged in the installer's `THIRD_PARTY_NOTICES.txt` and `LICENSE.txt`, and applicable corresponding source archives are published under the GitHub Releases tab.

**Inquiries & Commercial Licensing:** *[Gmail: thavoreakeng@gmail.com / Telegram: @engthavoreak]*
