# Realtime vs Deep Analysis Strategy

Three analysis modes. User chooses before analysis starts.

## Mode A: Live Preview (realtime feel)

- Sample every **8th frame** (for 30fps video = ~3.75 analysis FPS)
- Run only **lightweight extractors**: ColorGrading, VisualRhythm, Loudness
- Skip Tribe V2 in this pass
- Brain map updates every ~2 seconds
- Gives creator immediate "feel" of video

## Mode B: Deep Analysis (full accuracy)

- Process **all frames**
- Run **all extractors** including Tribe V2
- Takes 1–3 minutes for a 60-second video on RTX 4090
- Produces full anatomy report with replication parameters

## Mode C: Hybrid (recommended default)

1. Run **Mode A** while video plays (live feedback)
2. Automatically queue **Mode B** in background after video finishes
3. Brain map progressively gets sharper as deep analysis completes
4. No user action required

## Comparison

| | Live Preview | Deep Analysis | Hybrid |
|---|---|---|---|
| Frame rate | 3-4 FPS | Full 30 FPS | Live → Full |
| Extractors | Lightweight | All | Lightweight → All |
| Tribe V2 | No | Yes | No → Yes |
| Startup time | < 2s | < 5s | < 2s |
| R. 4090 (60s vid) | < 30s | 1-3 min | < 30s + bg |
| Best for | Quick preview | Final analysis | Default |

## Score Normalization

All scores stored as `score_per_second[t]` arrays (0.0–1.0), not cumulative totals.
This enables fair comparison between videos of different lengths.
