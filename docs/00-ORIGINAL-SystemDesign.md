# ViralBrain Analyzer — Full System Design Document
### Version 1.0 | RTX 3060 12GB | Tribe V2 | Short-Form Content Intelligence

---

## TABLE OF CONTENTS

1. Pre-Flight: Mental Dry Run & Failure Analysis
2. Architecture Philosophy
3. Full System Architecture
4. Module Breakdown
5. Data Flow Diagram (Text)
6. Error Handling & Fallback Matrix
7. Persistence & Crash Recovery
8. Realtime vs Deep Analysis Strategy
9. Plugin/Extensibility System
10. UI Layout Design
11. TDD — Test-Driven Development Plan
12. PRD — Product Requirements Document
13. Agent Coding Instructions

---

## 1. PRE-FLIGHT: MENTAL DRY RUN & FAILURE ANALYSIS

Before any code is written, here is every place this system can break, and how we prevent it.

### 1.1 VRAM Budget (RTX 3060, 12GB)

| Component | Estimated VRAM |
|---|---|
| Tribe V2 model (FP16) | ~6–8 GB |
| Video frame buffer (batch of 8 frames, 720p) | ~0.5 GB |
| Audio processing tensors | ~0.2 GB |
| UI/visualization renderer | ~0.1 GB |
| Safety headroom | ~1–2 GB |
| **Total** | **~10–11 GB** |

**Risk:** Loading a 4K video + Tribe V2 simultaneously = OOM crash.
**Mitigation:** Force 720p downscale on ingest. Implement VRAM monitor that pauses pipeline if free VRAM < 1.2GB. Tribe V2 loads in INT8 quantized mode by default unless user explicitly enables FP16.

### 1.2 Model Availability Risk

Tribe V2 may not be on HuggingFace main branch. Agent must:
- Check local path first (`./models/tribe-v2/`)
- Then check HuggingFace (`Tribe-V2` or `tribe-multimodal-v2`)
- Fallback: CLIP ViT-L/14 + Whisper for feature extraction if Tribe V2 unavailable
- Never crash silently — always tell user what model is loaded

### 1.3 Realtime Impossibility on 3060

True frame-by-frame realtime analysis at 30fps is NOT possible on a single 3060 with a large model loaded.
**Solution:** Two-tier architecture:
- **Live Preview Mode:** Analyze every 8th frame (approx 3–4 FPS analysis rate). Show live approximate brain map.
- **Deep Analysis Mode:** Post-process all frames after video completes. Full accuracy.
- User chooses mode before analysis starts.

### 1.4 Audio/Video Pipeline Decoupling

If audio and video are processed in the same thread, one crash kills both.
**Solution:** Separate processes (subprocess or multiprocessing), communicate via queue. Video pipeline and audio pipeline run independently, results merged by coordinator.

### 1.5 Brain Mapping is a Soft Layer

Tribe V2 does not output "dopamine response probability." It outputs embeddings/features.
The brain region mapping is a **configurable lookup table** (JSON) that maps:
- High contrast flash → Amygdala alert response
- Human face centered → Fusiform face area
- Speech clarity > 0.8 → Broca's area engagement
- Loudness spike LUFS > -6 → Auditory cortex + Arousal system
- etc.

This file lives at `config/brain_mapping.json` and is user-editable. This is the system's "intelligence layer" and must be versioned and documented.

### 1.6 Comparison Normalization

Comparing a 15s video to a 60s video requires per-second normalized scores, not total counts.
All scores stored as `score_per_second[t]` arrays, not cumulative totals.

### 1.7 Persistence Checkpointing

Analysis checkpoint saved every 50 frames to `sessions/{session_id}/checkpoint.json`.
If process dies, restart auto-detects incomplete session and offers resume.

---

## 2. ARCHITECTURE PHILOSOPHY

```
PRINCIPLE 1: Nothing shares state directly — everything communicates via events/queues.
PRINCIPLE 2: Every module is independently testable and replaceable.
PRINCIPLE 3: New feature extractors = drop a new file in /extractors/ folder. Nothing else changes.
PRINCIPLE 4: UI never holds analysis logic. UI only reads from a state store.
PRINCIPLE 5: Crash one module, the rest keep running and save what they have.
PRINCIPLE 6: All expensive operations are async. UI never blocks.
```

---

## 3. FULL SYSTEM ARCHITECTURE

```
viralbrain/
│
├── core/                          # Core runtime — never touch unless upgrading engine
│   ├── engine.py                  # Main orchestrator, starts/stops all modules
│   ├── event_bus.py               # Pub/sub event system (decouples all modules)
│   ├── session_manager.py         # Session lifecycle, checkpointing, resume
│   ├── vram_monitor.py            # Continuous VRAM watchdog with throttle signals
│   └── config_loader.py           # Loads + validates all JSON/YAML configs
│
├── ingest/                        # Video/audio input handling
│   ├── video_ingestor.py          # Loads video, downscales to 720p, extracts frames
│   ├── audio_extractor.py         # Separates audio track, converts to WAV
│   └── metadata_reader.py         # FPS, duration, resolution, codec info
│
├── extractors/                    # PLUGGABLE — add new .py file = new feature extractor
│   ├── base_extractor.py          # Abstract base class all extractors inherit from
│   ├── color_grading_extractor.py # LAB colorspace, LUT fingerprint, grade style
│   ├── visual_rhythm_extractor.py # Cut frequency, motion vectors, scene transitions
│   ├── face_extractor.py          # Face presence, expression, gaze direction
│   ├── text_overlay_extractor.py  # On-screen text, caption detection, font style
│   ├── audio_loudness_extractor.py# LUFS, peak, dynamic range per segment
│   ├── speech_extractor.py        # Whisper transcription, WPM, clarity score
│   ├── music_extractor.py         # BPM, key, energy, drops, beat alignment
│   └── tribe_v2_extractor.py      # Tribe V2 semantic embeddings + attention maps
│
├── brain_mapper/                  # Maps extracted features → neuroscience labels
│   ├── brain_mapper.py            # Core mapping engine
│   ├── normalizer.py              # Normalizes all scores to 0.0–1.0 per second
│   └── config/
│       └── brain_mapping.json     # USER-EDITABLE: feature → brain region rules
│
├── analyzer/                      # High-level analysis and pattern recognition
│   ├── hook_detector.py           # Detects "hook moments" (first 3s patterns)
│   ├── retention_scorer.py        # Predicts watch-through likelihood per segment
│   ├── anatomy_builder.py         # Builds the final "Viral Anatomy Report" object
│   └── comparator.py              # Compares two sessions side-by-side
│
├── storage/                       # All persistence logic
│   ├── session_store.py           # SQLite-backed session storage
│   ├── checkpoint.py              # Frame-level checkpoint read/write
│   ├── report_exporter.py         # Export to JSON / PDF / CSV
│   └── db/
│       └── viralbrain.db          # SQLite database (auto-created)
│
├── ui/                            # Frontend (FastAPI + React or Gradio)
│   ├── server.py                  # FastAPI backend, WebSocket for realtime
│   ├── websocket_streamer.py      # Streams analysis updates to UI in realtime
│   └── frontend/                  # React frontend (see UI Layout section)
│       ├── App.jsx
│       ├── components/
│       │   ├── VideoUploader.jsx
│       │   ├── BrainMapViewer.jsx
│       │   ├── TimelineHeatmap.jsx
│       │   ├── ComparePanel.jsx
│       │   ├── AnatomyReport.jsx
│       │   ├── VRAMGauge.jsx
│       │   └── ParameterExporter.jsx
│       └── store/
│           └── analysisStore.js   # Zustand state store
│
├── models/                        # Model files (gitignored, downloaded on first run)
│   ├── tribe-v2/
│   └── whisper-base/
│
├── config/
│   ├── brain_mapping.json
│   ├── extractor_config.yaml      # Enable/disable extractors, set params
│   └── system_config.yaml         # VRAM limits, batch sizes, mode defaults
│
├── tests/                         # Full test suite (see TDD section)
├── scripts/
│   ├── setup.py                   # First-run setup, model download, env check
│   └── benchmark.py               # Benchmark on current GPU, auto-tune batch sizes
│
├── main.py                        # Entry point
├── requirements.txt
└── README.md
```

---

## 4. MODULE BREAKDOWN

### 4.1 Event Bus (`core/event_bus.py`)

The nervous system of the entire application. Every module communicates ONLY through events. No direct imports between modules.

```
Events:
  VIDEO_LOADED          → payload: {session_id, path, fps, duration, resolution}
  FRAME_BATCH_READY     → payload: {session_id, frames[], frame_indices[]}
  AUDIO_READY           → payload: {session_id, wav_path, duration}
  EXTRACTOR_RESULT      → payload: {session_id, extractor_name, frame_idx, data}
  BRAIN_MAP_UPDATE      → payload: {session_id, timestamp_s, activations{}}
  CHECKPOINT_SAVED      → payload: {session_id, progress_pct}
  ANALYSIS_COMPLETE     → payload: {session_id, report_path}
  VRAM_WARNING          → payload: {free_mb, threshold_mb}
  ERROR_OCCURRED        → payload: {module, error_type, message, recoverable}
```

### 4.2 Base Extractor (`extractors/base_extractor.py`)

All extractors inherit from this. Adding a new extractor = create new file, inherit, register. Nothing else.

```python
class BaseExtractor:
    name: str                    # Unique extractor ID
    requires_gpu: bool           # Whether to skip if VRAM low
    batch_size: int              # Frames per batch
    output_schema: dict          # JSON schema of what this extractor outputs

    def extract_frames(self, frames, frame_indices) -> list[dict]: ...
    def extract_audio(self, wav_path, segment_start, segment_end) -> dict: ...
    def get_brain_mapping_keys(self) -> list[str]: ...  # What keys this feeds to brain_mapper
```

### 4.3 Color Grading Extractor

Extracts per-frame:
- LAB color space dominant values (L, A, B averages + std dev)
- Color temperature (warm/cool/neutral classification)
- Saturation level (0–1)
- Contrast ratio
- LUT style fingerprint (moody, clean, cinematic, vintage, etc.) via k-means clustering on color histogram
- Brightness timeline (for flash detection)

### 4.4 Tribe V2 Extractor

- Loads model from `models/tribe-v2/` (INT8 by default)
- Processes batches of 8 frames
- Outputs: semantic embeddings, attention heatmaps, visual salience scores
- Falls back to CLIP ViT-L/14 if Tribe V2 not found
- Reports current GPU memory before each batch, skips batch if < 1.2GB free

### 4.5 Brain Mapper (`brain_mapper/brain_mapper.py`)

Reads `config/brain_mapping.json` which contains rules like:

```json
{
  "rules": [
    {
      "name": "amygdala_alert",
      "label": "Amygdala — Threat/Surprise Response",
      "color": "#FF4444",
      "conditions": [
        {"extractor": "visual_rhythm", "key": "brightness_delta", "op": ">", "value": 0.4},
        {"extractor": "audio_loudness", "key": "peak_lufs", "op": ">", "value": -6}
      ],
      "condition_logic": "OR"
    },
    {
      "name": "dopamine_hook",
      "label": "Nucleus Accumbens — Reward/Curiosity",
      "color": "#FFD700",
      "conditions": [
        {"extractor": "speech", "key": "open_loop_detected", "op": "==", "value": true},
        {"extractor": "tribe_v2", "key": "novelty_score", "op": ">", "value": 0.65}
      ],
      "condition_logic": "AND"
    }
  ]
}
```

This config is fully user-editable. New brain regions = add a new rule object. No code change.

---

## 5. DATA FLOW DIAGRAM

```
[User drops video]
       │
       ▼
[VideoIngestor] ─── downscale 720p ──► [Frame Buffer Queue]
[AudioExtractor] ─────────────────────► [Audio WAV file]
       │
       ▼
[Session Manager] creates session_id, starts checkpoint timer
       │
       ▼
[VRAM Monitor] starts watchdog loop (checks every 2s)
       │
  ┌────┴──────────────────────────────────────────────┐
  ▼                                                   ▼
[Video Pipeline]                              [Audio Pipeline]
  │                                                   │
  ├─ ColorGradingExtractor                    ├─ LoudnessExtractor
  ├─ VisualRhythmExtractor                    ├─ SpeechExtractor (Whisper)
  ├─ FaceExtractor                            └─ MusicExtractor
  ├─ TextOverlayExtractor
  └─ TribeV2Extractor
  │                                                   │
  └─────────────────────► [Event Bus] ◄───────────────┘
                                │
                                ▼
                        [BrainMapper]
                        maps features → activations{}
                                │
                    ┌───────────┴───────────┐
                    ▼                       ▼
            [CheckpointSaver]      [WebSocket Streamer]
            (every 50 frames)      (realtime to UI)
                    │                       │
                    ▼                       ▼
            [SessionStore.db]       [React Frontend]
                                    ├─ BrainMapViewer
                                    ├─ TimelineHeatmap
                                    └─ VRAMGauge
                    │
                    ▼
            [AnatomyBuilder]
            builds final report object
                    │
                    ▼
            [ReportExporter]
            JSON / PDF / CSV output
```

---

## 6. ERROR HANDLING & FALLBACK MATRIX

| Error | Module | Behavior | User Sees |
|---|---|---|---|
| OOM / VRAM exhausted | TribeV2Extractor | Skip batch, reduce batch_size by 50%, retry. If 3x fail → disable GPU for this extractor, use CPU. | Yellow warning: "VRAM low — reduced batch size" |
| Tribe V2 model not found | TribeV2Extractor | Load CLIP ViT-L/14 fallback automatically | Orange notice: "Using CLIP fallback — semantic analysis limited" |
| Whisper STT failure | SpeechExtractor | Skip speech features for segment, mark as null | Gray badge: "Speech unavailable for 00:12–00:18" |
| Video codec unsupported | VideoIngestor | Re-encode with ffmpeg automatically, then retry | Spinner: "Converting video format…" |
| Audio track missing | AudioExtractor | Run video-only analysis, mark all audio features as null | Notice: "No audio track — visual analysis only" |
| Face detection CUDA error | FaceExtractor | Disable FaceExtractor for session, continue others | Warning logged, not shown (non-critical) |
| DB write failure | SessionStore | Write to fallback JSON file in /sessions/ | Silent fallback, logged |
| Analysis process crash | Engine | Catch top-level exception, save partial session, show resume option on next launch | Modal: "Previous session recovered — resume?" |
| WebSocket disconnect | WebSocketStreamer | Buffer updates, reconnect silently, replay missed frames | Seamless — user never sees disconnect |
| brain_mapping.json malformed | BrainMapper | Load default fallback brain_mapping.json from /defaults/ | Warning: "Custom brain map invalid — using defaults" |

**Global rule:** No module is allowed to crash the engine. Every module has a try/except at its top loop level that emits `ERROR_OCCURRED` event and marks itself as `degraded` instead of crashing.

---

## 7. PERSISTENCE & CRASH RECOVERY

### Session Structure on Disk

```
sessions/
└── {session_id}/           # e.g. 2024-01-15_viral_video_abc123/
    ├── meta.json            # Video path, settings, model used, start time
    ├── checkpoint.json      # {last_frame: 847, extractors_done: [...]}
    ├── frames/
    │   └── results_{000–999}.json   # Extractor outputs, batched by 1000 frames
    ├── audio_results.json   # Full audio analysis output
    ├── brain_timeline.json  # Per-second brain activation scores
    └── report.json          # Final anatomy report (written on completion)
```

### Checkpoint Logic

- Every 50 frames processed → write checkpoint.json (atomic write: write to .tmp, then rename)
- On startup: scan sessions/ for incomplete sessions (no report.json)
- If found: show "Resume session?" modal with progress bar
- Resume: skip already-processed frames, continue from checkpoint

### Atomic Write Pattern (prevents corruption)

```python
import json, os, tempfile

def safe_write(path, data):
    dir_ = os.path.dirname(path)
    with tempfile.NamedTemporaryFile('w', dir=dir_, delete=False, suffix='.tmp') as f:
        json.dump(data, f)
        tmp_path = f.name
    os.replace(tmp_path, path)  # Atomic on POSIX and Windows
```

---

## 8. REALTIME vs DEEP ANALYSIS STRATEGY

### Mode A: Live Preview (realtime feel)

- Sample every 8th frame (for 30fps video = ~3.75 analysis FPS)
- Run only lightweight extractors: ColorGrading, VisualRhythm, Loudness
- Skip Tribe V2 in this pass
- Brain map updates every ~2 seconds
- Gives creator "feel" of video as it plays

### Mode B: Deep Analysis (full accuracy)

- Process all frames
- Run all extractors including Tribe V2
- Takes 3–8 minutes for a 60-second video on RTX 3060
- Produces full anatomy report

### Mode C: Hybrid (recommended default)

1. Run Mode A while video plays (live feedback)
2. Automatically queue Mode B in background after video finishes
3. Brain map progressively gets sharper as deep analysis completes
4. No user action required

---

## 9. PLUGIN / EXTENSIBILITY SYSTEM

### Adding a New Feature Extractor (no other file changes needed)

1. Create `extractors/my_new_extractor.py`
2. Inherit from `BaseExtractor`
3. Set `name = "my_extractor"` (unique ID)
4. Implement `extract_frames()` and/or `extract_audio()`
5. Add brain mapping rules in `config/brain_mapping.json` referencing `"extractor": "my_extractor"`
6. Add to `config/extractor_config.yaml`:
   ```yaml
   my_extractor:
     enabled: true
     batch_size: 8
   ```
7. Done. Engine auto-discovers and loads all extractors at startup.

### Adding a New Brain Region Mapping

Edit `config/brain_mapping.json` only. No code change. Restart engine.

### Adding a New Export Format

Create `storage/exporters/my_format_exporter.py`, implement `export(session, output_path)`.
Register in `storage/report_exporter.py` registry dict. One line.

---

## 10. UI LAYOUT DESIGN

### Design Language: "Neuro-Dark"
- Background: #0A0A0F (near-black with blue undertone)
- Primary accent: #00E5FF (electric cyan)
- Secondary accent: #FF6B35 (neural orange)
- Success: #39FF14 (neon green)
- Warning: #FFD700 (gold)
- Danger: #FF2244 (alarm red)
- Font Display: "Space Mono" (monospace — scientific feel)
- Font Body: "DM Sans"
- All panels have subtle glassmorphism effect (backdrop-filter: blur(12px))

---

### SCREEN 1: HOME / SESSION MANAGER

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ⬡ VIRALBRAIN          [Sessions ▾]    [Settings]    [VRAM: 9.2/12GB ██░░░]  │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│              ╔═══════════════════════════════════════════╗                  │
│              ║                                           ║                  │
│              ║       DROP VIDEO HERE TO ANALYZE          ║                  │
│              ║                                           ║                  │
│              ║     [ Browse File ]  [ Paste URL ]        ║                  │
│              ║                                           ║                  │
│              ╚═══════════════════════════════════════════╝                  │
│                                                                              │
│   Analysis Mode:   ◉ Hybrid (Live + Deep)   ○ Live Only   ○ Deep Only       │
│                                                                              │
│   ─────────────── RECENT SESSIONS ──────────────────────────────────────    │
│                                                                              │
│   ┌─────────────────────┐  ┌─────────────────────┐  ┌───────────────────┐  │
│   │ 🟢 viral_dance.mp4  │  │ 🟡 cooking_reel.mp4  │  │ + Compare These   │  │
│   │ Jan 15 · 47s video  │  │ IN PROGRESS 67%      │  │                   │  │
│   │ Score: 8.7/10       │  │ [Resume]             │  │                   │  │
│   │ [Open] [Export]     │  │                      │  │                   │  │
│   └─────────────────────┘  └─────────────────────┘  └───────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

### SCREEN 2: ACTIVE ANALYSIS VIEW

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ⬡ VIRALBRAIN  ›  viral_dance.mp4        Mode: HYBRID    [■ Stop]   VRAM: ██ │
├─────────────────────────┬────────────────────────────────────────────────────┤
│                         │                                                    │
│   VIDEO PREVIEW         │      BRAIN ACTIVATION MAP (LIVE)                  │
│   ┌───────────────────┐ │   ┌────────────────────────────────────────────┐  │
│   │                   │ │   │          PREFRONTAL CORTEX     [0.72] ████  │  │
│   │   [video frame]   │ │   │          AMYGDALA              [0.88] █████ │  │
│   │                   │ │   │          NUCLEUS ACCUMBENS     [0.61] ████  │  │
│   │  ▶ 00:03 / 00:47  │ │   │          AUDITORY CORTEX       [0.94] █████ │  │
│   └───────────────────┘ │   │          VISUAL CORTEX (V4)    [0.83] █████ │  │
│                         │   │          FUSIFORM FACE AREA    [0.45] ███   │  │
│   ACTIVE EXTRACTORS:    │   │          BROCA'S AREA          [0.77] ████  │  │
│   ✓ ColorGrading        │   └────────────────────────────────────────────┘  │
│   ✓ VisualRhythm        │                                                    │
│   ✓ Face Detection      │   CURRENT FRAME SIGNALS:                           │
│   ✓ Speech (Whisper)    │   Color Temp: 6800K (Cool)  Sat: 0.74  Bright: 0.8 │
│   ⟳ TribeV2 (batch 3/8) │   Loudness: -8.2 LUFS   Speech WPM: 187           │
│   ✓ Loudness            │   Cut Rate: 3.2/sec   Motion: HIGH                 │
│   ✓ Music               │                                                    │
├─────────────────────────┴────────────────────────────────────────────────────┤
│  TIMELINE                                                                    │
│  0s──────────────────────────────────────────────────────────────────────47s │
│  ████████████████████▓▓▓▓████████████████████████░░░░░░░░██████████████████  │
│  [hook zone ◀]      [mid slump]          [retention drop]   [CTA zone]       │
│                                                                              │
│  [▶ Play Analysis]  Progress: 67% ███████████████░░░░░░░░   ETA: 2m 14s     │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

### SCREEN 3: ANATOMY REPORT VIEW

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ⬡ VIRALBRAIN  ›  viral_dance.mp4  ›  ANATOMY REPORT         [Export ▾]     │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  VIRAL SCORE: 8.7 / 10.0                  VIDEO ARCHETYPE: "Energy Hook"    │
│  ████████████████████████████░░           Genre: Dance  Length: 47s         │
│                                                                              │
│  ── HOOK ANATOMY (First 3 seconds) ─────────────────────────────────────────│
│  00:00–00:01  Flash cut + bass drop → Amygdala 0.92 ↑ Dopamine spike        │
│  00:01–00:02  Face in frame (smiling) → Fusiform 0.88 Mirror neuron trigger  │
│  00:02–00:03  Text overlay "WAIT FOR IT" → Curiosity loop opened            │
│                                                                              │
│  ── COLOR GRADING FINGERPRINT ─────────────────────────────────────────────│
│  Style: MOODY TEAL-ORANGE   Temp: 6800K avg   Sat: 0.71   Contrast: HIGH    │
│  LUT fingerprint: [████ teal]  [████ orange]  [░░ neutral]                  │
│                                                                              │
│  ── AUDIO BLUEPRINT ────────────────────────────────────────────────────────│
│  Peak LUFS: -6.1   Dynamic Range: 8.2dB   Speech WPM avg: 183               │
│  Music BPM: 128   Key: Am   Drop at: 00:14 (highest retention moment)       │
│                                                                              │
│  ── REPLICATION PARAMETERS ─────────────────────────────────────────────────│
│  These are the exact parameters to replicate this video's neurological impact│
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │ PARAMETER             TARGET VALUE       TOLERANCE    BRAIN TARGET   │   │
│  │ Color Temp            6700–6900K         ±200K        V4/Amygdala    │   │
│  │ Saturation            0.68–0.74          ±0.05        V4             │   │
│  │ Contrast Ratio        3.2–3.8            ±0.3         Amygdala       │   │
│  │ Cut Rate (first 5s)   2.8–3.5 cuts/sec   ±0.5        Amygdala       │   │
│  │ Peak LUFS             -8 to -5           ±2dB         Auditory+Amy.  │   │
│  │ Speech WPM            175–195            ±15          Broca's Area   │   │
│  │ Face in frame 0–3s    YES (required)     —            Fusiform       │   │
│  │ Open loop hook 0–3s   YES (required)     —            Nucleus Acc.   │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  [Copy Parameters JSON]  [Export PDF Report]  [Compare with another video ▸] │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

### SCREEN 4: COMPARE VIEW

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ⬡ VIRALBRAIN  ›  COMPARE                                  [+ Add Video]    │
├──────────────────────────┬─────────────────────────────────────────────────┤
│  VIDEO A                 │  VIDEO B                                          │
│  viral_dance.mp4         │  cooking_reel.mp4                                 │
│  Score: 8.7              │  Score: 6.2                                       │
├──────────────────────────┴─────────────────────────────────────────────────┤
│  BRAIN REGION COMPARISON                                                     │
│                                                                              │
│  Amygdala           A: ████████████  0.88  │  B: ██████░░░░  0.61           │
│  Nucleus Accumbens  A: ██████████░░  0.72  │  B: ████░░░░░░  0.41           │
│  Auditory Cortex    A: █████████████ 0.94  │  B: ███████░░░  0.68           │
│  Fusiform Face      A: ██████░░░░░░  0.45  │  B: ████████░░  0.71  ← B wins │
│  Visual Cortex V4   A: ████████████  0.83  │  B: ██████░░░░  0.58           │
│  Broca's Area       A: ██████████░░  0.77  │  B: ███░░░░░░░  0.32           │
│                                                                              │
│  ENGAGEMENT TIMELINE OVERLAY                                                 │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ (normalized 0–60s)      │
│  A: ▁▃▇██████████████▆▄▃▅█████████████████▄▂▁▃██████████████▇▄              │
│  B: ▁▂▄▅▆▅▄▃▂▃▄▄▄▅▅▅▄▃▃▃▄▅▆▅▅▄▃▂▂▁▂▃▂▂▁▁▂▃▄▅▄▃▃▃▃▃▃▂▂▁▁                    │
│                                                                              │
│  KEY DIFFERENCES:                                                            │
│  → A outperforms B in: hook (0–3s), audio impact, speech engagement          │
│  → B outperforms A in: face presence, warmth tone                            │
│  → B loses audience at 00:08 (no hook established in first 3s)               │
│                                                                              │
│  [Export Comparison Report]                                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

### SCREEN 5: SETTINGS

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ⬡ VIRALBRAIN  ›  SETTINGS                                                   │
├───────────────────────┬──────────────────────────────────────────────────────┤
│  GPU & PERFORMANCE    │                                                      │
│  Model Precision      │  ◉ INT8 (safe, default)  ○ FP16 (accurate, risky)    │
│  VRAM Safety Limit    │  [████████░░] 10.5 GB (threshold for pause)          │
│  Analysis Mode        │  ◉ Hybrid  ○ Live Only  ○ Deep Only                  │
│  Frame Sampling (Live)│  Every [8] frames                                    │
│                       │                                                      │
│  EXTRACTORS           │                                                      │
│  ✓ Color Grading      │  ○─────────────────────────────────────── enabled    │
│  ✓ Visual Rhythm      │  ○─────────────────────────────────────── enabled    │
│  ✓ Face Detection     │  ○─────────────────────────────────────── enabled    │
│  ✓ Speech (Whisper)   │  ○─────────────────────────────────────── enabled    │
│  ✓ Tribe V2           │  ○─────────────────────────────────────── enabled    │
│  ✓ Music Analysis     │  ○─────────────────────────────────────── enabled    │
│                       │                                                      │
│  BRAIN MAPPING        │  [Edit brain_mapping.json]  [Reset to Defaults]      │
│                       │                                                      │
│  STORAGE              │  Sessions folder: ./sessions/   [Change]             │
│                       │  Auto-export on complete: ✓ JSON  ○ PDF              │
│                       │  Keep sessions for: [30] days                        │
│                       │                                                      │
│  MODEL PATHS          │  Tribe V2: ./models/tribe-v2/   [Browse]             │
│                       │  Whisper:  ./models/whisper-base/ [Browse]           │
│                       │  [Check Models]  Status: ✓ Tribe V2  ✓ Whisper       │
└───────────────────────┴──────────────────────────────────────────────────────┘
```

---

## 11. TDD — TEST-DRIVEN DEVELOPMENT PLAN

### Test Structure

```
tests/
├── unit/
│   ├── test_event_bus.py
│   ├── test_session_manager.py
│   ├── test_vram_monitor.py
│   ├── test_color_grading_extractor.py
│   ├── test_audio_loudness_extractor.py
│   ├── test_speech_extractor.py
│   ├── test_brain_mapper.py
│   ├── test_normalizer.py
│   ├── test_hook_detector.py
│   ├── test_retention_scorer.py
│   ├── test_anatomy_builder.py
│   ├── test_checkpoint.py
│   └── test_report_exporter.py
├── integration/
│   ├── test_video_pipeline.py          # Full video → extractor → brain map flow
│   ├── test_audio_pipeline.py          # Full audio → extractor → brain map flow
│   ├── test_crash_recovery.py          # Kill process mid-analysis, verify resume
│   ├── test_vram_fallback.py           # Simulate OOM, verify fallback behavior
│   └── test_compare_two_videos.py      # Comparison accuracy test
├── fixtures/
│   ├── sample_video_10s.mp4            # Short test video (included in repo)
│   ├── sample_audio.wav
│   └── mock_tribe_v2_output.json       # For testing without GPU
└── conftest.py                         # pytest fixtures, mock GPU setup
```

### Key Test Cases

**TDD Rule: Write test first, then implement module.**

```python
# test_crash_recovery.py
def test_resume_after_crash():
    """If process dies at frame 400 of 800, resume should continue from frame 400"""
    session = start_analysis("fixtures/sample_video_10s.mp4")
    simulate_crash_at_frame(session, frame=400)
    resumed = resume_session(session.id)
    assert resumed.start_frame == 400
    assert resumed.existing_results_count == 400

# test_vram_fallback.py
def test_oom_reduces_batch_size():
    """OOM error should halve batch size and retry, not crash"""
    extractor = TribeV2Extractor(batch_size=8)
    with mock_oom_at_batch(2):
        result = extractor.extract_frames(get_test_frames(16), range(16))
    assert result is not None
    assert extractor.batch_size == 4  # Was halved

# test_brain_mapper.py
def test_amygdala_fires_on_brightness_spike():
    features = {"visual_rhythm": {"brightness_delta": 0.6}, "audio_loudness": {"peak_lufs": -5}}
    activations = BrainMapper().map(features, timestamp=3.0)
    assert activations["amygdala_alert"] > 0.7

# test_extractor_plugin.py
def test_new_extractor_auto_discovered():
    """Dropping a new extractor file should be auto-loaded by engine"""
    create_mock_extractor("test_new_extractor.py")
    engine = Engine()
    assert "test_new_extractor" in engine.loaded_extractors
```

---

## 12. PRD — PRODUCT REQUIREMENTS DOCUMENT

### Product: ViralBrain Analyzer v1.0

**Owner:** Solo developer / content creator
**Platform:** Local desktop app, RTX 3060 12GB, Windows/Linux
**Stack:** Python 3.11+, FastAPI, React, SQLite, PyTorch, OpenCV, Whisper, Tribe V2

---

### P0 — Must Have (v1.0 launch)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| P0-01 | Ingest MP4/MOV/AVI video files | Any standard video format loads within 10s |
| P0-02 | Extract color grading parameters per frame | LAB values, color temp, saturation, contrast output per frame |
| P0-03 | Extract audio loudness/clarity | LUFS, peak, dynamic range per 500ms segment |
| P0-04 | Extract speech features (Whisper) | WPM, clarity score, transcript per segment |
| P0-05 | Map features to brain regions | At least 6 brain regions mapped from config |
| P0-06 | Timeline heatmap visualization | Scrollable 0–Ns heatmap of brain activations |
| P0-07 | Anatomy Report output | Full parameter list with replication values |
| P0-08 | JSON export of report | Valid JSON with all parameters |
| P0-09 | Checkpoint/crash recovery | Resume from last checkpoint on next launch |
| P0-10 | VRAM watchdog | Auto-pause if VRAM < 1.2GB free, display gauge |

### P1 — Should Have (v1.1)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| P1-01 | Tribe V2 semantic analysis | Loaded and running, outputs novelty/attention scores |
| P1-02 | Face presence detection | Per-frame face detected/not-detected + expression |
| P1-03 | Music BPM/energy analysis | BPM, key, drop detection output |
| P1-04 | Video comparison mode | Two sessions compared side-by-side with diff highlights |
| P1-05 | PDF report export | Formatted PDF with charts |
| P1-06 | Hook zone detection | First 3s automatically annotated with hook type |

### P2 — Nice to Have (v1.2+)

| ID | Requirement | Acceptance Criteria |
|---|---|---|
| P2-01 | URL ingest (YouTube/TikTok) | Paste URL, auto-download and analyze |
| P2-02 | Batch analysis (multiple videos) | Queue system, analyze 10 videos overnight |
| P2-03 | Custom brain mapping UI | Edit brain_mapping.json from UI, not just file |
| P2-04 | "Recipe generator" | Input target brain activations, output production parameters |
| P2-05 | CSV export for spreadsheet use | All frame-level data as CSV |

### Non-Functional Requirements

| Requirement | Target |
|---|---|
| Analysis speed (60s video, Hybrid mode) | Live preview starts < 5s, deep analysis < 8 min |
| Max VRAM usage | Never exceed 11GB (1GB headroom always maintained) |
| UI response time | Any UI interaction responds within 100ms |
| Session recovery | 100% of analyzed frames preserved through crash |
| Uptime for daily usage | Run 8+ hours without memory leak or degradation |
| Extensibility | New extractor addable in < 30 min with zero core changes |

---

## 13. AGENT CODING INSTRUCTIONS

### Phase 1: Foundation (build first, nothing else until done)

1. Build `core/event_bus.py` — simple pub/sub, fully tested
2. Build `core/session_manager.py` with checkpoint logic — fully tested
3. Build `core/vram_monitor.py` — fully tested with mocked torch
4. Build `extractors/base_extractor.py` — abstract class only
5. Build `storage/session_store.py` — SQLite CRUD, fully tested

### Phase 2: Ingest & Extraction

6. Build `ingest/video_ingestor.py` — use OpenCV + ffmpeg fallback
7. Build `ingest/audio_extractor.py` — use ffmpeg subprocess
8. Build `extractors/color_grading_extractor.py`
9. Build `extractors/audio_loudness_extractor.py`
10. Build `extractors/speech_extractor.py` (Whisper)

### Phase 3: Brain Mapping

11. Create `config/brain_mapping.json` with 8+ rules
12. Build `brain_mapper/brain_mapper.py`
13. Build `brain_mapper/normalizer.py`

### Phase 4: Analysis Layer

14. Build `analyzer/hook_detector.py`
15. Build `analyzer/anatomy_builder.py`
16. Build `analyzer/comparator.py`

### Phase 5: API + UI

17. Build `ui/server.py` FastAPI with WebSocket endpoint
18. Build React frontend (5 screens as designed above)
19. Wire WebSocket realtime updates to BrainMapViewer

### Phase 6: Tribe V2 + Advanced Extractors

20. Build `extractors/tribe_v2_extractor.py` with CLIP fallback
21. Build `extractors/face_extractor.py`
22. Build `extractors/music_extractor.py`

### Phase 7: Polish

23. `scripts/setup.py` — auto-install, model download, GPU check
24. Full integration tests
25. README.md

### Critical Rules for the Agent

- **Never use global state.** Everything through event_bus or passed as arguments.
- **Every file starts with a module docstring** explaining what it does and does NOT do.
- **All JSON writes use the atomic safe_write pattern** (write to .tmp, then os.replace).
- **No extractor may import from another extractor.** Only base_extractor.
- **UI components never call extractors directly.** Only read from store / WebSocket.
- **All GPU calls wrapped in try/except torch.cuda.OutOfMemoryError** — always handle.
- **Python type hints required on all function signatures.**
- **No bare `except:` clauses** — always catch specific exception types or `Exception`.

---

*Document version: 1.0 | ViralBrain Analyzer | RTX 3060 12GB Optimized*
