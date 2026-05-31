# ViralBrain Analyzer — Documentation Index

> NextJS + Python/FastAPI | Dockerized on RunPod RTX 4090 | Short-Form Content Intelligence

## Doc Map

| # | File | Focus | For Agent |
|---|---|---|---|
| 00 | `00-ORIGINAL-SystemDesign.md` | Raw 821-line original design doc | Reference source |
| 01 | `01-ARCHITECTURE-PHILOSOPHY.md` | Core principles, system architecture tree | Phase 0 — must read first |
| 02 | `02-MODULE-BREAKDOWN.md` | Every module, its file, responsibility, inputs/outputs | Phase 1–4 reference |
| 03 | `03-DATA-FLOW.md` | Event bus spec, pipeline flow, WebSocket streaming | Phase 1 (event_bus), Phase 5 (WS) |
| 04 | `04-ERROR-HANDLING.md` | Full error matrix, fallback behavior per module | All phases — cross-ref |
| 05 | `05-PERSISTENCE.md` | Session store, checkpoint logic, crash recovery | Phase 1 (session_manager) |
| 06 | `06-REALTIME-STRATEGY.md` | Live Preview vs Deep Analysis vs Hybrid modes | Phase 5 (UI mode toggle) |
| 07 | `07-PLUGIN-SYSTEM.md` | How to add extractors, brain rules, exporters | Phase 2-4 (extensibility) |
| 08 | `08-UI-LAYOUT.md` | All 5 screens: Home, Analysis, Report, Compare, Settings | Phase 5 (React frontend) |
| 09 | `09-TDD-PLAN.md` | Unit/integration test structure, key test cases | All phases — write tests first |
| 10 | `10-PRD.md` | P0/P1/P2 requirements, acceptance criteria | Phase validation |
| 11 | `11-AGENT-INSTRUCTIONS.md` | 7 build phases, critical rules, ordering | **Agent build plan** |
| 12 | `12-DEPLOYMENT-RUNPOD.md` | Docker, RTX 4090, RunPod, NextJS cloud arch | **New — read before building** |

## Build Phases (from 11-AGENT-INSTRUCTIONS)

```
Phase 1: Foundation     → core/ + storage/ + base_extractor
Phase 2: Ingest+Extract → ingest/ + first 3 extractors
Phase 3: Brain Mapping  → brain_mapper/ + config/
Phase 4: Analysis Layer → hook_detector, anatomy_builder, comparator
Phase 5: API + UI       → FastAPI server, React frontend, WebSocket
Phase 6: Advanced Ext.  → Tribe V2, Face, Music extractors
Phase 7: Polish         → setup script, integration tests, README
```

## Key Architecture Shift (v1.0 → v2.0)

| Original (Local) | New (Cloud) |
|---|---|
| RTX 3060 12GB | RTX 4090 24GB on RunPod |
| Desktop app | NextJS + FastAPI + Docker |
| Local SQLite | PostgreSQL / SQLite in container |
| Direct file system | Docker volumes |
| Single user | Web-based multi-session |
