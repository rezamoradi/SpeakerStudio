


# SpeakerStudio

> **[Read the Editorial Showcase ](https://rezamoradi.github.io/SpeakerStudio/)** — A visual, article-style overview of SpeakerStudio.

**An offline-first desktop studio built for privacy, speed, and everyday local productivity.**

SpeakerStudio is a standalone desktop application designed for users and teams who want to work with multi-speaker recordings on their own hardware without sending files to external servers, waiting on cloud queues, or managing recurring subscription fees.

---
[Watch the Desktop Walkthrough](https://github.com/user-attachments/assets/496b2d42-f56e-4f74-a363-31ba59ecf211)
## Demo & Showcase

[![SpeakerStudio Walkthrough](docs/demo-preview.png)](https://github.com/user-attachments/assets/496b2d42-f56e-4f74-a363-31ba59ecf211)

[Watch full walkthrough video](https://github.com/user-attachments/assets/496b2d42-f56e-4f74-a363-31ba59ecf211)
---

## Why SpeakerStudio Exists

Many audio and transcription tools force a trade-off between convenience and control:
* **Cloud tools** are easy to start, but raise confidentiality concerns for meetings, interviews, legal notes, and private archives.
* **Heavy enterprise suites** add licensing friction, account gates, and interface clutter that slow down routine work.
* **SpeakerStudio** focuses on a calm, focused desktop workflow where your media stays local, your workspace stays readable, and your hardware does the work.

---

## Core Capabilities & User Experience

* **100% Local Privacy:** Everything runs on the user's machine with zero telemetry, zero uploads, and no network dependency during normal operation.
* **Everyday File Compatibility:** Works smoothly with common audio and video containers containing audio, making it practical for real-world folders rather than only lab test files.
* **Clean Studio Workspace:**
  * Synchronized horizontal waveform zoom for inspecting dense moments closely.
  * Smooth audio playback while transcription is underway so you can review context without losing momentum.
  * Clear speaker lanes and a dedicated unresolved track so uncertain moments are never silently discarded.
* **Bring-Your-Own-Weights Flexibility:** Keeps the application package lean by letting you point to your own local transcription weights when needed, load them on demand, and release memory when finished.
* **Self-Contained Release:** Packaged as an independent desktop release without relying on a separate development repository.

---

## Hardware Readiness & Real-World Expectations

Performance depends primarily on whether you run on a dedicated GPU or CPU-only workstation, as well as whether you include optional transcription:

| Usage Profile | Best Fit | What to Expect |
| :--- | :--- | :--- |
| **Core Review (No Transcription)** | Laptops, desktops, and workstations | Near real-time or faster on modern GPUs; practical for batch review on strong CPUs |
| **Fast Transcription Workflow** | 12–16 GB+ GPU workstations | Balanced speed and memory footprint for regular client and team turnaround |
| **Maximum-Detail Transcription** | High-memory GPUs / patient batch runs | Highest throughput cost; best suited for offline queues rather than live turnarounds |

### Measured Reference Workstation
All numbers below were recorded on a single Windows workstation (**Intel Core i9-14900K**, **63.7 GB DDR5 RAM**, **NVIDIA GeForce RTX 4080 SUPER 16 GB**) using a 45.1-second, 3-speaker recording, normalized to a **1-minute** rate:

* **Core processing (without transcription):** ~7 seconds per minute on the reference GPU (~40 seconds per minute on CPU-only)[cite: 14, 15].
* **With fast transcription profile:** ~18 seconds per minute on the reference GPU (peak dedicated VRAM around **4.2 GB** across stages)[cite: 14, 15].
* **With heavy transcription profile:** ~73 seconds total per minute on the reference GPU (estimates for other GPUs scale by relative hardware class)[cite: 14, 15].

---

## Hardware Planning Guide (1 Minute of Audio, 3 Speakers)

| Hardware Tier | Reference Basis | Core Only (s/min) | Core + Heavy Transcription (s/min) |
| :--- | :--- | :---: | :---: |
| **CPU-Only (i9-class)** | Measured[cite: 14, 15] | ~40[cite: 14, 15] | ~69[cite: 14, 15] |
| **Entry Workstation GPU (12 GB class)** | Estimated[cite: 14, 15] | ~16[cite: 14, 15] | ~160[cite: 14, 15] |
| **Reference GPU (16 GB class)** | Measured[cite: 14, 15] | ~7[cite: 14, 15] | ~73[cite: 14, 15] |
| **Flagship GPU (24 GB class)** | Estimated[cite: 14, 15] | ~3[cite: 14, 15] | ~26[cite: 14, 15] |

---

## Commercial & Deployment Notes

* **Predictable Capacity:** Sequential memory cleanup between stages keeps peak GPU memory comfortable on 16 GB cards[cite: 14, 15].
* **Client Recommendations:** For commercial delivery where turnaround time matters, favor the faster transcription profile over the heaviest one[cite: 14].
* **Honest Boundaries:** Difficult recordings—such as heavy crosstalk, very similar voices, or missing optional local assets—may leave portions marked as unresolved for manual review rather than guessing.
* **Environment Stability:** Long GPU sessions on flaky drivers or hardware should be run in manageable, resumable batches[cite: 14, 15].

---

## Documentation Index

* `BENCHMARKS.md` — Raw benchmark tables and methodology notes[cite: 14, 15].
* `گزارش_بنچمارک.md` — Detailed Persian hardware report[cite: 14].
* `docs/index.html` — Editorial showcase page for GitHub Pages.
