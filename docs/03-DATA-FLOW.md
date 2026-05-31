# Data Flow & Event Bus Specification

## Complete Data Flow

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

## Event Bus API

The event bus is a simple in-process pub/sub. No external message broker needed.

### Interface

```python
# event_bus.py
class EventBus:
    def publish(self, event_type: str, payload: dict) -> None: ...
    def subscribe(self, event_type: str, callback: Callable[[dict], None]) -> UUID: ...
    def unsubscribe(self, subscription_id: UUID) -> None: ...
    def clear(self) -> None: ...
```

### Event Catalog

| Event | When | Publisher | Subscribers | Payload |
|---|---|---|---|---|
| `VIDEO_LOADED` | Video file accepted | VideoIngestor | SessionManager, VRAMMonitor | `{session_id, path, fps, duration, resolution}` |
| `FRAME_BATCH_READY` | Frames extracted | VideoIngestor | All extractors | `{session_id, frames[], frame_indices[]}` |
| `AUDIO_READY` | Audio extracted | AudioExtractor | Audio extractors | `{session_id, wav_path, duration}` |
| `EXTRACTOR_RESULT` | Extractor finished batch | Any extractor | BrainMapper, CheckpointSaver | `{session_id, extractor_name, frame_idx, data}` |
| `BRAIN_MAP_UPDATE` | Brain map computed | BrainMapper | WebSocketStreamer, UI | `{session_id, timestamp_s, activations{}}` |
| `CHECKPOINT_SAVED` | Checkpoint written | CheckpointSaver | UI (progress) | `{session_id, progress_pct}` |
| `ANALYSIS_COMPLETE` | Full analysis done | AnatomyBuilder | UI, ReportExporter | `{session_id, report_path}` |
| `VRAM_WARNING` | VRAM low | VRAMMonitor | Engine (throttle), UI | `{free_mb, threshold_mb}` |
| `ERROR_OCCURRED` | Any module error | Any module | Engine, UI | `{module, error_type, message, recoverable}` |

### WebSocket Stream (to Frontend)

The WebSocket streamer subscribes to `BRAIN_MAP_UPDATE`, `CHECKPOINT_SAVED`, `VRAM_WARNING`, and `ERROR_OCCURRED` events and relays them to the React frontend.

**Message format (server → client):**
```json
{
  "type": "brain_map_update",
  "session_id": "abc123",
  "timestamp": 3.0,
  "activations": {
    "amygdala_alert": 0.88,
    "dopamine_hook": 0.72,
    "auditory_cortex": 0.94
  }
}
```

## Pipeline Concurrency

- Video pipeline and audio pipeline run in **separate processes** (subprocess or multiprocessing)
- Communicate via EventBus (in-memory queue)
- One crash does NOT kill the other
- Each pipeline has its own error recovery

## VRAM Monitor Watchdog

```
Loop (every 2 seconds):
  1. Check torch.cuda.memory_allocated()
  2. If free VRAM < 1.2GB → emit VRAM_WARNING
  3. Engine receives VRAM_WARNING → reduces batch sizes by 50%
  4. If 3 consecutive warnings → switch to CPU for GPU extractors
  5. If VRAM recovers → restore batch sizes gradually
```
