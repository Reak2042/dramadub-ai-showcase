# DramaDub AI

**Multi-Story Windows Desktop Dubbing, Viral Recap & Voiceover Studio**  
*Created by **THAVOREAK ENG***

> A fast, local-first Windows desktop studio built for drama recap creators, dubbing teams, and video producers — delivering bilingual **Khmer (`KM`)** and **English (`EN`)** dubbing, 5 specialized storytelling modes, non-blocking batch queues, and hardware-accelerated NVENC video production on consumer 8 GB+ NVIDIA RTX GPUs.

![DramaDub AI v1.4.0 — Batch Queue Studio](assets/hero_batch_queue.png)

---

## Five Specialized Studio Modes

DramaDub AI separates every production workflow into its own dedicated mode with immutable per-job recipes, so creators can queue different formats side by side without settings colliding:

| Mode | Best For | Key Capabilities |
| :--- | :--- | :--- |
| **Dialogue Dub** | Multi-character drama episodes | Automatic vocal separation, per-line speaker gender classification, distinct cast voice assignment, and scene-synced pacing |
| **Direct Dub** | Fast single-voice dubbing | Streamlined single-narrator dubbing that preserves original episode timing and background atmosphere |
| **Story Recap** | Viral 3rd-person drama recaps | Punchy third-person narration, tight dead-air trimming, viral pacing presets, and smooth sidechain-ducked BGM |
| **Actor POV Recap** | 1st-person protagonist recaps | First-person retrospective storytelling with automatic or manual protagonist gender routing and high-contrast hooks |
| **Voiceover Studio** | Screen recordings, explainers & demos | Observational commentary and keyframe-assisted voiceover creation with optional original audio ducking |

---

## Studio Workflow Highlights

- **Bilingual Khmer (`KM`) & English (`EN`) Parity**: Consistent voice routing, typography, external-AI script round-tripping, and clean language-separated export folders (`Exports/<Story>/<KM|EN>/<Mode|Combined>/`).
- **Concurrent Multitasking Batch Queue**: Drop new episodes or entire folders mid-run, inspect scripts, audition voices, and preview or remix completed videos while another episode renders in the background.
- **Interactive Script Review & Speaker Cast Control**: Edit individual lines with surgical single-line audio rebuilds, bulk copy/paste polished scripts, track 5-state review progress across 50–100+ episode batches, and rescue silent speech gaps in one click.
- **Post-Export Quick Remix**: Fine-tune playback speed and background audio balance in seconds without re-running transcription or voice synthesis.
- **Seamless Episode Combiner & Live Preview**: Merge multi-episode compilations with zero-drift transitions, subtitle-safe visual presets, and timed text/logo watermarks — with instant live frame preview and parallel execution alongside the Batch Queue.
- **Clean-PC Commercial Installer**: Pre-bundled vocal separation, pre-bundled CPU speaker gender model, bundled Khmer typography, commercial-safe synthetic factory voices, and hardware-bound licensing with 7-day offline grace and 1-click self-service PC transfer.

![DramaDub AI v1.4.0 — Script Review & Speaker Cast](assets/script_review.png)

---

## Verified v1.4.0 Benchmarks & Quality Gates

Measured on Windows 11 (x64) with an 8 GB NVIDIA RTX 4060:

| Metric | Verified Result |
| :--- | :--- |
| **UI Click Responsiveness** | `74.4 ms` average (non-blocking main thread, zero `(Not Responding)` freezes) |
| **Live Mid-Run Queue Add** | `14.31 ms` to append & lock a new episode while a batch is actively rendering |
| **Timeline Speech Coverage** | `97–100%` end-to-end episode narration & dialogue coverage |
| **CPU Speaker Gender Scoring** | `2.67 s` per episode (`0 MiB` GPU VRAM overhead) |
| **Hardware Video Encoding** | Native `h264_nvenc` acceleration with automatic CPU fallback |
| **Automated Verification Suite** | `44/44` unit & integration tests passing (`0` failures) |
| **Global UI & Clipping Audit** | `191/191` visible controls verified across `1280×720` & `1536×864` (`0` dead, `0` clipped) |

---

## High-Level Architecture & Stack

- **Desktop Studio UI**: Native Windows dark-mode desktop interface engineered for multi-story batch production and responsive multitasking.
- **Local GPU AI Pipeline**: Isolated per-stage local CUDA execution ensuring clean VRAM reset between stages on 8 GB RTX GPUs.
- **Hardware Media Engine**: Hardware-accelerated video rendering, pre-normalized audio ducking, static Khmer & English subtitle burn-in, and zero-drift multi-clip combining.
- **Commercial Licensing**: Hardware-bound cryptographic activation with offline grace lease verification and self-service device deactivation.

![DramaDub AI v1.4.0 — About & License Controls](assets/about_v140.png)

---

## Product Demo

> **3-Minute Walkthrough Video:** *[Demo video link coming soon — covers Multi-Story Dashboard, 5-Mode Batch Queue, Script Review, Quick Remix, and Live Combine Preview]*

---

## Commercial License & Notices

**Copyright (c) 2026 THAVOREAK ENG. All Rights Reserved.**

DramaDub AI is proprietary commercial software. This repository is a public product showcase only and does not distribute application source code.  
Third-party open-source components bundled in the Windows installer are acknowledged in the installer's `THIRD_PARTY_NOTICES.txt` and `LICENSE.txt`.

**Inquiries & Commercial Licensing:** *[Insert your official website / contact email / Telegram]*
