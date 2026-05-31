# Plugin & Extensibility System

## Adding a New Feature Extractor

**No other file changes needed beyond creating the file.**

1. Create `backend/extractors/my_new_extractor.py`
2. Inherit from `BaseExtractor`:

```python
from backend.extractors.base_extractor import BaseExtractor

class MyNewExtractor(BaseExtractor):
    name = "my_extractor"  # Unique ID
    requires_gpu = False
    batch_size = 8
    output_schema = {
        "type": "object",
        "properties": {
            "my_feature": {"type": "number"},
            "my_other_feature": {"type": "string"}
        }
    }

    def extract_frames(self, frames, frame_indices) -> list[dict]:
        # Implement your extraction logic
        results = []
        for frame, idx in zip(frames, frame_indices):
            results.append({"my_feature": 0.5, "my_other_feature": "hello"})
        return results

    def extract_audio(self, wav_path, segment_start, segment_end) -> dict:
        return {"my_feature": 0.5}

    def get_brain_mapping_keys(self) -> list[str]:
        return ["my_feature"]
```

3. Add brain mapping rules in `config/brain_mapping.json` referencing `"extractor": "my_extractor"`
4. Add to `config/extractor_config.yaml`:
```yaml
my_extractor:
  enabled: true
  batch_size: 8
```
5. **Done.** Engine auto-discovers and loads all extractors at startup.

## Adding a New Brain Region Mapping

Edit `config/brain_mapping.json` **only**. No code change. Restart engine.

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

### Brain Region Reference

| Region | Label | Color | Trigger |
|---|---|---|---|
| amygdala_alert | Amygdala — Threat/Surprise | #FF4444 | Bright flash OR loud sound |
| dopamine_hook | Nucleus Accumbens — Reward | #FFD700 | Open loop + novelty |
| auditory_cortex | Auditory Cortex — Sound | #8A2BE2 | Speech clarity > 0.7 |
| visual_cortex_v4 | Visual Cortex V4 | #00E5FF | High saturation/contrast |
| fusiform_face | Fusiform Face Area | #39FF14 | Face detected in frame |
| brocas_area | Broca's Area — Speech | #FF6B35 | High WPM + clarity |
| mirror_neurons | Mirror Neuron System | #FF69B4 | Face expression detected |
| prefrontal_cortex | Prefrontal Cortex — Attention | #00CED1 | Complex scene transition |

## Adding a New Export Format

Create `backend/storage/exporters/my_format_exporter.py`:
```python
from backend.storage.report_exporter import ExportRegistry

def export_my_format(session, output_path):
    # Implement your export logic
    pass

ExportRegistry.register("my_format", export_my_format)
```

## Adding a New AI Model

Drop model files in `backend/models/{model_name}/`. Update config. Engine auto-detects.
