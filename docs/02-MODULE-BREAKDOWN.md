# Module Breakdown

Every module with its file path, responsibility, inputs, outputs, and dependencies.

---

## 1. Core Runtime (`backend/core/`)

### `engine.py`
**Role:** Main orchestrator — starts/stops all modules, manages lifecycle.
**Inputs:** Config from `config_loader.py`
**Outputs:** Runs modules, handles shutdown
**Dependencies:** All core modules

### `event_bus.py`
**Role:** Pub/sub nervous system. Every module communicates ONLY through events.
**Events:**
```
VIDEO_LOADED          → {session_id, path, fps, duration, resolution}
FRAME_BATCH_READY     → {session_id, frames[], frame_indices[]}
AUDIO_READY           → {session_id, wav_path, duration}
EXTRACTOR_RESULT      → {session_id, extractor_name, frame_idx, data}
BRAIN_MAP_UPDATE      → {session_id, timestamp_s, activations{}}
CHECKPOINT_SAVED      → {session_id, progress_pct}
ANALYSIS_COMPLETE     → {session_id, report_path}
VRAM_WARNING          → {free_mb, threshold_mb}
ERROR_OCCURRED        → {module, error_type, message, recoverable}
```
**Dependencies:** None (zero-dependency pub/sub)

### `session_manager.py`
**Role:** Session lifecycle, ID generation, checkpoint state.
**Dependencies:** `event_bus.py`

### `vram_monitor.py`
**Role:** Continuous VRAM watchdog. Checks every 2s. Emits VRAM_WARNING.
**Dependencies:** PyTorch CUDA

### `config_loader.py`
**Role:** Load + validate all JSON/YAML configs from `config/` directory.

---

## 2. Ingestion (`backend/ingest/`)

### `video_ingestor.py`
**Role:** Load video, downscale to 720p, extract frames, emit FRAME_BATCH_READY.
**Inputs:** Video file path
**Outputs:** Batches of frames
**Fallback:** Re-encode with ffmpeg if codec unsupported

### `audio_extractor.py`
**Role:** Separate audio track, convert to 16kHz WAV, emit AUDIO_READY.
**Inputs:** Video file path
**Outputs:** WAV file path + metadata
**Fallback:** No-audio = null audio features

### `metadata_reader.py`
**Role:** Read FPS, duration, resolution, codec info from video.

---

## 3. Feature Extractors (`backend/extractors/`)

All inherit from `base_extractor.py`:

```python
class BaseExtractor:
    name: str                    # Unique ID
    requires_gpu: bool           # Skip if VRAM low
    batch_size: int              # Frames per batch
    output_schema: dict          # JSON schema of outputs

    def extract_frames(self, frames, frame_indices) -> list[dict]: ...
    def extract_audio(self, wav_path, segment_start, segment_end) -> dict: ...
    def get_brain_mapping_keys(self) -> list[str]: ...
```

### Extractors (in priority order):

| # | Extractor | GPU? | Output | Brain Keys |
|---|---|---|---|---|
| 1 | `color_grading_extractor.py` | No | LAB values, color temp, saturation, contrast, LUT style | `brightness_delta`, `color_temp`, `saturation` |
| 2 | `visual_rhythm_extractor.py` | No | Cut frequency, motion vectors, scene transitions | `cut_rate`, `motion_level` |
| 3 | `audio_loudness_extractor.py` | No | LUFS, peak, dynamic range per 500ms | `peak_lufs`, `dynamic_range` |
| 4 | `speech_extractor.py` | Yes* | Whisper transcript, WPM, clarity | `speech_clarity`, `open_loop_detected`, `wpm` |
| 5 | `face_extractor.py` | Yes | Face presence, expression, gaze | `face_present`, `expression` |
| 6 | `music_extractor.py` | No | BPM, key, energy, drops | `bpm`, `musical_energy` |
| 7 | `tribe_v2_extractor.py` | Yes | Semantic embeddings, attention maps, novelty | `novelty_score`, `attention_intensity`, `salience` |

*Whisper can run on CPU but is faster on GPU.

---

## 4. Brain Mapper (`backend/brain_mapper/`)

### `brain_mapper.py`
**Role:** Maps extractor features → neuroscience brain region activations using `config/brain_mapping.json`
**Inputs:** Extractor results (from event bus)
**Outputs:** Per-second brain activation scores {region_name: 0.0–1.0}

### `normalizer.py`
**Role:** Normalize all scores to 0.0–1.0 per-second arrays. Ensures fair comparison across different video lengths.

### `config/brain_mapping.json`
**Role:** User-editable rule file. Each rule has conditions (extractor, key, operator, value) and logic (AND/OR).

---

## 5. Analyzer (`backend/analyzer/`)

### `hook_detector.py`
**Role:** Analyze first 3 seconds for hook patterns. Detect hook types (open loop, visual flash, audio drop, face hook).
**Outputs:** Hook type, intensity score, timestamp

### `retention_scorer.py`
**Role:** Predict watch-through likelihood per segment. Uses weighted combination of brain activations.
**Outputs:** Per-second retention curve (0.0–1.0)

### `anatomy_builder.py`
**Role:** Build final "Viral Anatomy Report" — aggregate all data into structured report with replication parameters.
**Outputs:** Report JSON with sections: hook anatomy, color fingerprint, audio blueprint, replication params

### `comparator.py`
**Role:** Compare two sessions side-by-side. Calculates diff scores per brain region.
**Outputs:** Comparison report JSON

---

## 6. Storage (`backend/storage/`)

### `session_store.py`
**Role:** SQLite-backed session CRUD. Auto-creates database.
**Fallback:** JSON file if DB write fails.

### `checkpoint.py`
**Role:** Atomic write checkpoint every 50 frames. `safe_write()` pattern (write .tmp → os.replace).

### `report_exporter.py`
**Role:** Export reports as JSON / PDF / CSV. Registry pattern for adding new formats.

---

## 7. API & UI

### `backend/ui/server.py`
**Role:** FastAPI server with REST endpoints + WebSocket for realtime streaming.
**Endpoints:** POST /upload, GET /sessions, GET /sessions/{id}, WS /ws/{session_id}

### `frontend/` (NextJS)
**Role:** React frontend with 5 screens. See `08-UI-LAYOUT.md` for full spec.
**State:** Zustand store — UI reads from store, never calls extractors directly.
