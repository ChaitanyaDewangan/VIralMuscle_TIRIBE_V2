# Agent Coding Instructions

> For OpenCode / coding agent — build phases in order. Read all phase docs first.

## Critical Rules

1. **Never use global state.** Everything through event_bus or passed as arguments.
2. **Every file starts with a module docstring** explaining what it does and does NOT do.
3. **All JSON writes use the atomic safe_write pattern** (write to .tmp, then os.replace).
4. **No extractor may import from another extractor.** Only base_extractor.
5. **UI components never call extractors directly.** Only read from store / WebSocket.
6. **All GPU calls wrapped in try/except torch.cuda.OutOfMemoryError** — always handle.
7. **Python type hints required on all function signatures.**
8. **No bare `except:` clauses** — always catch specific exception types or `Exception`.
9. **TDD: Write test first, then implement module.**
10. **All changes pushed to `main` branch with descriptive commit messages.**

## Directory Structure (to create)

```
VIralMuscle_TIRIBE_V2/
├── frontend/                    # NextJS application
│   ├── pages/
│   ├── components/
│   ├── store/
│   ├── styles/
│   ├── public/
│   ├── next.config.js
│   ├── tailwind.config.js
│   ├── package.json
│   └── tsconfig.json
├── backend/
│   ├── core/
│   │   ├── __init__.py
│   │   ├── engine.py
│   │   ├── event_bus.py
│   │   ├── session_manager.py
│   │   ├── vram_monitor.py
│   │   └── config_loader.py
│   ├── ingest/
│   │   ├── __init__.py
│   │   ├── video_ingestor.py
│   │   ├── audio_extractor.py
│   │   └── metadata_reader.py
│   ├── extractors/
│   │   ├── __init__.py
│   │   ├── base_extractor.py
│   │   ├── color_grading_extractor.py
│   │   ├── visual_rhythm_extractor.py
│   │   ├── audio_loudness_extractor.py
│   │   ├── speech_extractor.py
│   │   ├── face_extractor.py
│   │   ├── music_extractor.py
│   │   └── tribe_v2_extractor.py
│   ├── brain_mapper/
│   │   ├── __init__.py
│   │   ├── brain_mapper.py
│   │   └── normalizer.py
│   ├── analyzer/
│   │   ├── __init__.py
│   │   ├── hook_detector.py
│   │   ├── retention_scorer.py
│   │   ├── anatomy_builder.py
│   │   └── comparator.py
│   ├── storage/
│   │   ├── __init__.py
│   │   ├── session_store.py
│   │   ├── checkpoint.py
│   │   ├── report_exporter.py
│   │   └── exporters/
│   ├── ui/
│   │   ├── __init__.py
│   │   ├── server.py
│   │   ├── websocket_streamer.py
│   │   └── routes/
│   ├── models/                  # Downloaded at runtime (gitignored)
│   ├── __init__.py
│   └── main.py
├── config/
│   ├── brain_mapping.json
│   ├── extractor_config.yaml
│   └── system_config.yaml
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── fixtures/
│   └── conftest.py
├── scripts/
│   ├── setup.py
│   └── benchmark.py
├── docker/
│   ├── Dockerfile.frontend
│   ├── Dockerfile.backend
│   └── docker-compose.yml
├── docs/
├── requirements.txt
├── .gitignore
└── README.md
```

## Build Phases

### Phase 1: Foundation
1. `core/event_bus.py` — pub/sub with subscribe/unsubscribe/publish/clear
2. `core/session_manager.py` — session ID, lifecycle, checkpoint state
3. `core/vram_monitor.py` — torch CUDA watchdog loop
4. `core/config_loader.py` — YAML + JSON config loader with validation
5. `extractors/base_extractor.py` — abstract class
6. `storage/session_store.py` — SQLite CRUD
7. `storage/checkpoint.py` — atomic safe_write checkpoint
8. Tests for ALL of the above

### Phase 2: Ingest & Extraction
9. `ingest/video_ingestor.py` — OpenCV + ffmpeg fallback
10. `ingest/audio_extractor.py` — ffmpeg subprocess
11. `ingest/metadata_reader.py` — FPS, duration, codec
12. `extractors/color_grading_extractor.py`
13. `extractors/audio_loudness_extractor.py`
14. `extractors/speech_extractor.py` (Whisper)
15. `extractors/visual_rhythm_extractor.py`
16. Tests for ALL extractors

### Phase 3: Brain Mapping
17. `config/brain_mapping.json` with 8+ rules
18. `brain_mapper/brain_mapper.py` — rule engine
19. `brain_mapper/normalizer.py` — per-second normalization
20. Tests for brain mapper

### Phase 4: Analysis Layer
21. `analyzer/hook_detector.py`
22. `analyzer/retention_scorer.py`
23. `analyzer/anatomy_builder.py`
24. `analyzer/comparator.py`
25. Tests for all analyzers

### Phase 5: API + UI
26. `backend/ui/server.py` — FastAPI with REST + WebSocket
27. `backend/ui/websocket_streamer.py` — realtime brain map streaming
28. NextJS frontend scaffold (package.json, tailwind, pages)
29. All React components (see 08-UI-LAYOUT.md)
30. Zustand store + WebSocket client
31. Integration tests: WebSocket, full pipeline

### Phase 6: Advanced Extractors
32. `extractors/tribe_v2_extractor.py` + CLIP fallback
33. `extractors/face_extractor.py`
34. `extractors/music_extractor.py`
35. Tests for advanced extractors

### Phase 7: Docker & Polish
36. `docker/Dockerfile.frontend` — NextJS build + nginx serve
37. `docker/Dockerfile.backend` — Python FastAPI + GPU support
38. `docker/docker-compose.yml` — frontend + backend + volumes
39. `scripts/setup.py` — model download, env check, GPU benchmark
40. `scripts/benchmark.py` — auto-tune batch sizes for RTX 4090
41. Integration tests (crash recovery, VRAM fallback, compare)
42. `README.md` with deploy instructions
43. `.gitignore` (models/, sessions/, __pycache__, .env, node_modules/)
44. `requirements.txt` with pinned versions
