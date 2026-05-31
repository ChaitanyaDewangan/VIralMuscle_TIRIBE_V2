# Persistence & Crash Recovery

## Session Structure on Disk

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

## Checkpoint Logic

```
1. Every 50 frames processed → write checkpoint.json (atomic write)
2. On startup: scan sessions/ for incomplete sessions (no report.json)
3. If found: show "Resume session?" modal with progress bar
4. Resume: skip already-processed frames, continue from checkpoint
```

## Atomic Write Pattern

```python
import json, os, tempfile

def safe_write(path: str, data: dict) -> None:
    """Write JSON atomically — write to .tmp, then os.replace.
    Prevents corruption if process dies mid-write."""
    dir_ = os.path.dirname(path)
    with tempfile.NamedTemporaryFile('w', dir=dir_, delete=False, suffix='.tmp') as f:
        json.dump(data, f)
        tmp_path = f.name
    os.replace(tmp_path, path)  # Atomic on POSIX and Windows
```

## Crash Recovery Flow

```
User opens app
     │
     ▼
Scan sessions/ directory
     │
     ├── All sessions have report.json → Show session list (normal)
     │
     └── Session with checkpoint.json but no report.json → Show resume modal
              │
              ▼
     User clicks "Resume"
              │
              ▼
     Read checkpoint.json → find last_frame and extractors_done
              │
              ▼
     Load existing frame results up to last_frame
              │
              ▼
     Continue extraction from last_frame + 1
              │
              ▼
     BrainMapper re-processes all accumulated results
              │
              ▼
     Analysis completes naturally → write report.json
```

## Database (SessionStore)

**Backend:** SQLite via Python `sqlite3` module
**Tables:**
- `sessions` — id, created_at, video_name, duration, status, report_path
- `results` — session_id, frame_idx, extractor_name, data (JSON blob)
- `brain_activations` — session_id, timestamp_s, region, score

**Fallback:** If SQLite write fails → write to JSON file in `/sessions/session_id/fallback.json`
