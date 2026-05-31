# TDD — Test-Driven Development Plan

## Test Structure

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
│   ├── test_video_pipeline.py        # Full video → extractor → brain map flow
│   ├── test_audio_pipeline.py        # Full audio → extractor → brain map flow
│   ├── test_crash_recovery.py        # Kill process mid-analysis, verify resume
│   ├── test_vram_fallback.py         # Simulate OOM, verify fallback behavior
│   ├── test_websocket_stream.py      # WS connection, reconnect, replay
│   └── test_compare_two_videos.py    # Comparison accuracy test
├── fixtures/
│   ├── sample_video_10s.mp4          # Short test video (included in repo)
│   ├── sample_audio.wav
│   └── mock_tribe_v2_output.json     # For testing without GPU
└── conftest.py                       # pytest fixtures, mock GPU setup
```

## Key Test Cases

### Rule: Write test first, then implement module.

### Core Tests

```python
# test_event_bus.py
def test_publish_subscribe():
    """Subscribers receive events published after subscription"""
    bus = EventBus()
    received = []
    bus.subscribe("TEST", lambda p: received.append(p))
    bus.publish("TEST", {"data": 1})
    assert len(received) == 1
    assert received[0] == {"data": 1}

def test_unsubscribe():
    """Unsubscribed callbacks no longer receive events"""
    bus = EventBus()
    received = []
    sub_id = bus.subscribe("TEST", lambda p: received.append(p))
    bus.unsubscribe(sub_id)
    bus.publish("TEST", {"data": 1})
    assert len(received) == 0

def test_no_leak_across_events():
    """Events of different types don't cross-pollinate"""
    bus = EventBus()
    received = []
    bus.subscribe("TYPE_A", lambda p: received.append(p))
    bus.publish("TYPE_B", {"data": 1})
    assert len(received) == 0
```

### Crash Recovery

```python
# test_crash_recovery.py
def test_resume_after_crash():
    """If process dies at frame 400 of 800, resume should continue from frame 400"""
    session = start_analysis("fixtures/sample_video_10s.mp4")
    simulate_crash_at_frame(session, frame=400)
    resumed = resume_session(session.id)
    assert resumed.start_frame == 400
    assert resumed.existing_results_count == 400
```

### VRAM Fallback

```python
# test_vram_fallback.py
def test_oom_reduces_batch_size():
    """OOM error should halve batch size and retry, not crash"""
    extractor = TribeV2Extractor(batch_size=8)
    with mock_oom_at_batch(2):
        result = extractor.extract_frames(get_test_frames(16))
    assert result is not None
    assert extractor.batch_size == 4

def test_three_oom_causes_cpu_fallback():
    """3 consecutive OOM → switch to CPU mode"""
    extractor = TribeV2Extractor(batch_size=8)
    with mock_oom_on_all_batches():
        result = extractor.extract_frames(get_test_frames(16))
    assert extractor.use_gpu == False
```

### Brain Mapper

```python
# test_brain_mapper.py
def test_amygdala_fires_on_brightness_spike():
    features = {"visual_rhythm": {"brightness_delta": 0.6},
                "audio_loudness": {"peak_lufs": -5}}
    activations = BrainMapper().map(features, timestamp=3.0)
    assert activations["amygdala_alert"] > 0.7

def test_rule_logical_and():
    """AND logic requires all conditions to fire"""
    # Only one condition met → should NOT fire
    features = {"speech": {"open_loop_detected": True},
                "tribe_v2": {"novelty_score": 0.3}}  # below 0.65 threshold
    activations = BrainMapper().map(features, timestamp=3.0)
    assert activations.get("dopamine_hook", 0) == 0.0
```

### Plugin Discovery

```python
# test_extractor_plugin.py
def test_new_extractor_auto_discovered():
    """Dropping a new extractor file should be auto-loaded by engine"""
    create_mock_extractor("test_new_extractor.py")
    engine = Engine()
    assert "test_new_extractor" in engine.loaded_extractors
```

### Checkpoint

```python
# test_checkpoint.py
def test_checkpoint_writes_every_50_frames():
    session = create_session()
    for i in range(100):
        process_frame(session, i)
        if (i + 1) % 50 == 0:
            assert checkpoint_exists(session.id, frame=i)
            checkpoint = read_checkpoint(session.id)
            assert checkpoint["last_frame"] == i

def test_checkpoint_atomic_write():
    """Killing process mid-write should not corrupt checkpoint"""
    checkpoint_path = "sessions/test/checkpoint.json"
    with mock_kill_during_write():
        safe_write(checkpoint_path, {"data": "test"})
    # File should be either fully written or not exist (.tmp cleaned)
    assert not checkpoint_path.endswith('.tmp')
```

## Test Runner Config

```python
# conftest.py
@pytest.fixture
def mock_gpu():
    """Disable CUDA for tests that don't need real GPU"""
    with patch('torch.cuda.is_available', return_value=False):
        yield

@pytest.fixture
def sample_video():
    """Provide sample video path"""
    return os.path.join(FIXTURES_DIR, "sample_video_10s.mp4")

@pytest.fixture
def mock_tribe_output():
    """Load mock Tribe V2 output for offline testing"""
    with open(os.path.join(FIXTURES_DIR, "mock_tribe_v2_output.json")) as f:
        return json.load(f)
```