# PRD — Product Requirements Document

## Product: ViralBrain Analyzer v1.0

**Owner:** Solo developer / content creator
**Platform:** Web app — NextJS frontend + FastAPI backend | Dockerized on RunPod RTX 4090
**Stack:** Python 3.11+, FastAPI, NextJS 14+, PostgreSQL/SQLite, PyTorch, OpenCV, Whisper, Tribe V2

---

## P0 — Must Have (v1.0 launch)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| P0-01 | Ingest MP4/MOV/AVI video files via browser upload | Any standard format loads within 10s, shows preview |
| P0-02 | Extract color grading parameters per frame | LAB values, color temp, saturation, contrast per frame |
| P0-03 | Extract audio loudness/clarity | LUFS, peak, dynamic range per 500ms segment |
| P0-04 | Extract speech features (Whisper) | WPM, clarity score, transcript per segment |
| P0-05 | Map features to brain regions | At least 6 brain regions mapped from config |
| P0-06 | Timeline heatmap visualization | Scrollable 0–Ns heatmap of brain activations |
| P0-07 | Anatomy Report output | Full parameter list with replication values |
| P0-08 | JSON export of report | Valid JSON with all parameters, one-click copy |
| P0-09 | Checkpoint/crash recovery | Resume from last checkpoint on page refresh/reconnect |
| P0-10 | VRAM watchdog | Auto-throttle if VRAM < 1.2GB free, display gauge |
| P0-11 | Dockerized deployment | Single docker-compose up runs frontend + backend + DB |
| P0-12 | RunPod GPU acceleration | Analysis uses RTX 4090 CUDA, falls back gracefully if unavailable |

## P1 — Should Have (v1.1)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| P1-01 | Tribe V2 semantic analysis | Loaded and running, outputs novelty/attention scores |
| P1-02 | Face presence detection | Per-frame face detected/not-detected + expression |
| P1-03 | Music BPM/energy analysis | BPM, key, drop detection output |
| P1-04 | Video comparison mode | Two sessions compared side-by-side with diff highlights |
| P1-05 | PDF report export | Formatted PDF with charts |
| P1-06 | Hook zone detection | First 3s automatically annotated with hook type |
| P1-07 | Mobile-responsive UI | All screens work on 320px–1440px without layout breakage |

## P2 — Nice to Have (v1.2+)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| P2-01 | URL ingest (YouTube/TikTok) | Paste URL, auto-download and analyze |
| P2-02 | Batch analysis (multiple videos) | Queue system, analyze 10 videos overnight |
| P2-03 | Custom brain mapping UI | Edit brain_mapping.json from UI, not just file |
| P2-04 | Recipe generator | Input target brain activations, output production parameters |
| P2-05 | CSV export for spreadsheet use | All frame-level data as CSV |
| P2-06 | Multi-user sessions | Login, session isolation, shared reports |

## Non-Functional Requirements

| Requirement | Target |
|---|---|
| Analysis speed (60s video, Hybrid mode) | Live preview starts < 5s, deep analysis < 3 min |
| Max VRAM usage | Never exceed 22GB on 24GB card (2GB headroom) |
| UI response time | Any UI interaction responds within 100ms |
| Session recovery | 100% of analyzed frames preserved through crash/reconnect |
| Uptime for daily usage | Run 8+ hours without memory leak or degradation |
| Extensibility | New extractor addable in < 30 min with zero core changes |
| Docker image size | < 8GB (model weights downloaded at runtime) |
| First load time | Cold start < 30s including model download |