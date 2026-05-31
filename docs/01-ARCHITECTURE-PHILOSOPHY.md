# Architecture Philosophy & System Overview

## Core Principles

```
PRINCIPLE 1: Nothing shares state directly — everything communicates via events/queues.
PRINCIPLE 2: Every module is independently testable and replaceable.
PRINCIPLE 3: New feature extractors = drop a new file in /extractors/ folder.
PRINCIPLE 4: UI never holds analysis logic. UI only reads from a state store.
PRINCIPLE 5: Crash one module, the rest keep running and save what they have.
PRINCIPLE 6: All expensive operations are async. UI never blocks.
PRINCIPLE 7: All GPU calls wrapped in OOM handlers — degrade gracefully, never crash.
```

## Deployment Architecture (v2.0 — RunPod Cloud)

```
┌──────────────────────┐       ┌──────────────────────────────────────┐
│   User's Browser     │       │       RunPod RTX 4090 Pod           │
│   (NextJS Frontend)  │◄─────►│                                      │
│                      │ HTTP  │  ┌──────────┐  ┌──────────────────┐  │
│  - Video Upload      │  WS   │  │  Docker  │  │  Python FastAPI  │  │
│  - Brain Map Viewer  │       │  │  Nginx   │  │  Backend         │  │
│  - Timeline Heatmap  │       │  │  (reverse│  │                  │  │
│  - Compare Panel     │       │  │  proxy)  │  │  - Event Bus     │  │
│  - VRAM Gauge        │       │  │          │  │  - Extractors    │  │
│                      │       │  │  NextJS  │  │  - Brain Mapper  │  │
│                      │       │  │  Static  │  │  - Tribe V2/CLIP │  │
│                      │       │  │  + SSR   │  │  - Whisper       │  │
│                      │       │  └──────────┘  └──────────────────┘  │
│                      │       │         │              │              │
└──────────────────────┘       │         └──────┬───────┘              │
                               │                ▼                      │
                               │     ┌──────────────────┐              │
                               │     │  PostgreSQL/SQLite│              │
                               │     │  + Session Store  │              │
                               │     │  + Checkpoints    │              │
                               │     └──────────────────┘              │
                               └──────────────────────────────────────┘
```

## System Directory Tree (v2.0)

```
viralbrain/
├── frontend/                    # NextJS application
│   ├── pages/                   # 5 screens
│   ├── components/              # React components
│   └── store/                   # Zustand state
├── backend/
│   ├── core/                    # Event bus, session manager, VRAM monitor
│   ├── ingest/                  # Video/audio ingestion
│   ├── extractors/              # Pluggable feature extractors
│   ├── brain_mapper/            # Feature → brain region mapping
│   ├── analyzer/                # Hook detection, scoring, reports
│   ├── storage/                 # DB, checkpointing, exporters
│   └── models/                  # ML models (downloaded at runtime)
├── config/                      # YAML + JSON configs
├── tests/                       # Unit + integration
├── scripts/                     # Setup + benchmark
├── docker/
│   ├── Dockerfile.frontend
│   ├── Dockerfile.backend
│   └── docker-compose.yml
└── docs/                        # This documentation
```

## VRAM Budget (RTX 4090 24GB)

| Component | Estimated VRAM |
|---|---|
| Tribe V2 model (FP16) | ~6–8 GB |
| Video frame buffer (batch 16, 720p) | ~0.5 GB |
| Audio processing | ~0.2 GB |
| UI renderer | ~0.1 GB |
| Safety headroom | ~5–10 GB |
| **Total** | **~14 GB of 24 GB available** |

> RTX 4090 has 2x the VRAM of the original RTX 3060 — allows FP16 mode, larger batches, and all extractors simultaneously.
