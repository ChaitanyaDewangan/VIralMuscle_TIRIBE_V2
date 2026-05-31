# Error Handling & Fallback Matrix

## Error Matrix

| Error | Module | Behavior | User Sees |
|---|---|---|---|
| OOM / VRAM exhausted | TribeV2Extractor | Skip batch, reduce batch_size by 50%, retry. 3x fail → CPU mode | Yellow warning: "VRAM low — reduced batch size" |
| Tribe V2 model not found | TribeV2Extractor | Load CLIP ViT-L/14 fallback automatically | Orange notice: "Using CLIP fallback — semantic analysis limited" |
| Whisper STT failure | SpeechExtractor | Skip speech features for segment, mark as null | Gray badge: "Speech unavailable for 00:12–00:18" |
| Video codec unsupported | VideoIngestor | Re-encode with ffmpeg automatically, then retry | Spinner: "Converting video format…" |
| Audio track missing | AudioExtractor | Run video-only analysis, mark audio features null | Notice: "No audio track — visual analysis only" |
| Face detection CUDA error | FaceExtractor | Disable FaceExtractor for session, continue others | Warning logged, not shown (non-critical) |
| DB write failure | SessionStore | Write to fallback JSON file in /sessions/ | Silent fallback, logged |
| Analysis process crash | Engine | Catch top-level exception, save partial, show resume | Modal: "Previous session recovered — resume?" |
| WebSocket disconnect | WebSocketStreamer | Buffer updates, reconnect silently, replay missed | Seamless — user never sees disconnect |
| brain_mapping.json malformed | BrainMapper | Load default fallback from /defaults/ | Warning: "Custom brain map invalid — using defaults" |
| Network failure (RunPod) | Upload | Retry with exponential backoff, 3 attempts | "Upload failed — retrying..." |
| Docker container restart | Docker/Orch | Persistent volumes preserve sessions | Brief reconnect, state restored |

## Global Rule

> No module is allowed to crash the engine. Every module has a try/except at its top loop level that emits `ERROR_OCCURRED` event and marks itself as `degraded` instead of crashing.

## Degradation Protocol

```
1. Module detects error → emits ERROR_OCCURRED with recoverable=true/false
2. Engine marks module as 'degraded' in module registry
3. If recoverable: engine retries with backoff (2s, 4s, 8s max)
4. If not recoverable: engine continues without this module
5. UI shows degraded modules with orange badge
6. On module recovery: engine marks as 'healthy', UI badge turns green
```

## Implementation Pattern

```python
# Every module's main loop follows this pattern:
class SomeExtractor(BaseExtractor):
    async def run(self):
        try:
            while True:
                event = await self.event_bus.wait_for(...)
                result = await self.process(event)
                self.event_bus.publish("EXTRACTOR_RESULT", result)
        except torch.cuda.OutOfMemoryError:
            self.degrade("OOM", recoverable=True)
            self.batch_size = max(1, self.batch_size // 2)
            self.event_bus.publish("ERROR_OCCURRED", {
                "module": self.name, "error_type": "OOM",
                "message": f"Reduced batch to {self.batch_size}", "recoverable": True
            })
        except Exception as e:
            self.degrade(f"Fatal: {str(e)}", recoverable=False)
            self.event_bus.publish("ERROR_OCCURRED", {
                "module": self.name, "error_type": "FATAL",
                "message": str(e), "recoverable": False
            })
```

## Code Rules (Critical)

1. **All GPU calls** wrapped in `try/except torch.cuda.OutOfMemoryError`
2. **No bare `except:` clauses** — always catch specific types or `Exception`
3. **All JSON writes** use atomic `safe_write` pattern (`.tmp` → `os.replace`)
4. **Never crash silently** — always log and emit ERROR_OCCURRED
