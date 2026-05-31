# UI Layout Design — "Neuro-Dark" Theme

## Design Token System

### Color System

| Token | HEX | RGB | Usage |
|---|---|---|---|
| `--bg-primary` | `#0A0A0F` | `10,10,15` | Main background |
| `--bg-secondary` | `#12121A` | `18,18,26` | Card/surface background |
| `--bg-tertiary` | `#1A1A26` | `26,26,38` | Elevated surfaces, modals |
| `--bg-glass` | `rgba(18,18,26,0.8)` | — | Glassmorphism panels |
| `--accent-primary` | `#00E5FF` | `0,229,255` | Electric cyan — primary CTA, active states |
| `--accent-secondary` | `#FF6B35` | `255,107,53` | Neural orange — secondary actions, alerts |
| `--success` | `#39FF14` | `57,255,20` | Neon green — completed, healthy |
| `--warning` | `#FFD700` | `255,215,0` | Gold — degraded, in-progress |
| `--danger` | `#FF2244` | `255,34,68` | Alarm red — errors, OOM |
| `--text-primary` | `#EAEAEA` | `234,234,234` | Body text |
| `--text-secondary` | `#8888AA` | `136,136,170` | Secondary/label text |
| `--text-muted` | `#555577` | `85,85,119` | Placeholder, disabled |
| `--border` | `rgba(0,229,255,0.15)` | — | Subtle borders |
| `--border-active` | `rgba(0,229,255,0.5)` | — | Active/focused borders |

### Typography Scale

| Level | Font | Size | Weight | Line Height | Usage |
|---|---|---|---|---|---|
| Display | `Space Mono` | `2rem` (32px) | 700 | 1.2 | Logo, hero scores |
| H1 | `DM Sans` | `1.5rem` (24px) | 600 | 1.3 | Page titles |
| H2 | `DM Sans` | `1.25rem` (20px) | 600 | 1.35 | Section headers |
| H3 | `DM Sans` | `1rem` (16px) | 600 | 1.4 | Card titles |
| Body | `DM Sans` | `0.875rem` (14px) | 400 | 1.5 | Paragraphs |
| Body Small | `DM Sans` | `0.75rem` (12px) | 400 | 1.5 | Labels, metadata |
| Mono | `Space Mono` | `0.8125rem` (13px) | 400 | 1.4 | Data values, scores |
| Mono Small | `Space Mono` | `0.6875rem` (11px) | 400 | 1.4 | VRAM gauge, timestamps |

### Spacing System (4px grid)

| Token | Value |
|---|---|
| `--space-xs` | 4px |
| `--space-sm` | 8px |
| `--space-md` | 16px |
| `--space-lg` | 24px |
| `--space-xl` | 32px |
| `--space-2xl` | 48px |
| `--space-3xl` | 64px |

### Border Radius

| Token | Value | Usage |
|---|---|---|
| `--radius-sm` | 4px | Buttons, inputs |
| `--radius-md` | 8px | Cards, panels |
| `--radius-lg` | 12px | Modals, drop zones |
| `--radius-xl` | 16px | Full-screen panels |
| `--radius-full` | 9999px | Pills, badges |

### Shadows

| Token | Value |
|---|---|
| `--shadow-sm` | `0 2px 8px rgba(0,0,0,0.3)` |
| `--shadow-md` | `0 4px 16px rgba(0,0,0,0.4)` |
| `--shadow-lg` | `0 8px 32px rgba(0,0,0,0.5)` |
| `--shadow-glow` | `0 0 20px rgba(0,229,255,0.15)` |

### Z-Index Scale

| Layer | Value |
|---|---|
| Base | `0` |
| Card | `10` |
| Dropdown | `50` |
| Sticky Header | `100` |
| Modal Backdrop | `200` |
| Modal | `210` |
| Toast | `300` |
| Tooltip | `400` |

---

## Responsive Breakpoints

| Name | Min Width | Layout | Target |
|---|---|---|---|
| `mobile` | 0–639px | Single column, stacked | Phones |
| `tablet` | 640–1023px | 2-column grid, collapsible sidebars | Tablets, large phones |
| `desktop` | 1024–1439px | Full layout, 2-3 column | Laptops |
| `wide` | 1440px+ | Max-width 1440px centered + extra spacing | Large monitors |

### Mobile-First Design Rules

1. **Default = mobile** — every screen must work at 320px width minimum
2. **Progressive enhancement** — add columns, sidebars, and hover effects at tablet+
3. **Touch targets** — all tappable areas ≥ 44×44px (WCAG minimum)
4. **No horizontal scroll** — content wraps/scrolls vertically on mobile
5. **Bottom navigation** on mobile, sidebar navigation on desktop
6. **Collapsible sections** — all panels collapsible with animated accordion

---

## UI/UX Features

### Core UX Principles

1. **Zero learning curve** — upload a video, get instant feedback. No tutorial needed.
2. **Live feedback** — brain map updates every 2s during analysis. No blank loading states.
3. **Graceful degradation** — if GPU is busy, lightweight extractors still run. UI never freezes.
4. **Progress persistence** — close the browser mid-analysis? Resume from exact frame next time.
5. **Dark by default** — Neuro-Dark theme is the only theme. No light mode toggle needed.
6. **Keyboard navigable** — all actions available via keyboard shortcuts.
7. **One-click export** — replication parameters copyable in one tap. No PDF hunting.

### Micro-interactions

| Interaction | Animation | Duration | Easing |
|---|---|---|---|
| Button hover | Background color + glow | 200ms | ease-out |
| Card hover | Scale 1.02 + shadow lift | 200ms | ease-out |
| Brain bar update | Width tween + color pulse | 300ms | ease-in-out |
| Timeline scroll | Smooth snap to nearest second | 400ms | cubic-bezier |
| Modal open | Fade in + scale 0.95→1 | 250ms | ease-out |
| Toast appear | Slide up + fade | 300ms | ease-out |
| Progress bar | Fluid width transition | 500ms | linear |
| VRAM gauge | Color lerp (green→yellow→red) | 500ms | ease-in-out |
| Session card | Swipe to delete (mobile) | Follow finger | spring |

### Loading States

| State | UI Treatment |
|---|---|
| Initial upload | Pulsing upload zone border, "Analyzing..." text |
| Frame extraction | Progress bar with frame count (e.g., "47/840 frames") |
| Extractor running | Animated spinner per extractor + "⟳ TribeV2 (batch 3/8)" |
| Brain mapping | Gradient sweep on brain region bars |
| Report generation | Skeleton loader matching report layout |
| Upload error | Red border shake + error message below upload zone |

### Empty States

- **No sessions yet:** "Drop your first video to see the magic" with demo video button
- **No compare target:** "Select a second session to compare" with session picker
- **No export data:** "Complete analysis first" — disabled button with tooltip

### Accessibility (A11y)

- All interactive elements have `aria-label` descriptions
- Color not sole indicator — brain regions use labels + colors + icons
- Focus visible ring: `outline: 2px solid var(--accent-primary)`
- Reduced motion respected: `@media (prefers-reduced-motion: reduce)`
- Minimum contrast ratio 4.5:1 for all text
- Screen reader announcements on analysis events via `aria-live="polite"`
- Font size respects user's `font-size` setting (rem units, not px)

---

## Screen-by-Screen Specifications

### Screen 1: Home / Session Manager

**Path:** `/`

**Desktop Layout (1024px+):**
```
┌──────────────────────────────────────────────────────────────────────────┐
│  ⬡ VIRALBRAIN     [Sessions ▾]  [Settings ⚙]   VRAM: 18.2/24GB [███]  │ ← Header (sticky)
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│          ╔═══════════════════════════════════════════╗                  │
│          ║                                           ║                  │
│          ║       DROP VIDEO HERE TO ANALYZE          ║                  │ ← Upload Zone
│          ║                                           ║                  │    min-h: 240px
│          ║     [ Browse File ]  [ Paste URL ]        ║                  │
│          ╚═══════════════════════════════════════════╝                  │
│                                                                          │
│   Analysis Mode: ◉ Hybrid  ○ Live Only  ○ Deep Only    [Start Analysis] │ ← Mode Selector
│                                                                          │
│   ── RECENT SESSIONS ─────────────────────────────────────────────        │
│                                                                          │
│   [Card] viral_dance.mp4  │ [Card] cooking_reel.mp4   │ [+ New]         │ ← 3-col grid
│   Score: 8.7              │ IN PROGRESS 67%           │                 │    gap: md
│   Jan 15 · 47s            │ [Resume ▸]                │ Compare tool    │
└──────────────────────────────────────────────────────────────────────────┘
```

**Mobile Layout (< 640px):**
```
┌─────────────────┐
│ ⬡ VB  [≡]      │ ← Hamburger, VRAM gauge hidden
├─────────────────┤
│                 │
│  [Upload Zone]  │ ← Full width, min-h: 180px
│  Drag or tap    │
│                 │
│ Mode: ◉ Hybrid  │
│ [Start]         │
├─────────────────┤
│ RECENT          │
│ [Card] full w   │ ← Single column, horizontal scroll
│ [Card] full w   │    snap-scroll-x
└─────────────────┘
```

**Component Specs:**

| Component | Props | States |
|---|---|---|
| `VideoUploader` | `onFile(file)`, `onUrl(url)`, `accept`, `maxSize` | idle, drag-over, uploading, error |
| `ModeSelector` | `modes[]`, `selected`, `onChange` | active, disabled |
| `SessionCard` | `session`, `onOpen`, `onResume`, `onDelete` | default, hover, completed, in-progress, failed |
| `VRAMGauge` | `used`, `total`, `threshold` | safe(yellow → red), warning, critical |

---

### Screen 2: Active Analysis View

**Path:** `/analysis/[sessionId]`

**Desktop Layout:**
```
┌──────────────────────────────────────────────────────────────────────────┐
│ ⬡ VB  ›  viral_dance.mp4    Mode: HYBRID   [■ Stop]   VRAM: [████] 78%  │
├───────────────────┬──────────────────────────────────────────────────────┤
│                   │                                                      │
│  VIDEO PREVIEW    │      BRAIN ACTIVATION MAP (LIVE)                    │
│  ┌─────────────┐ │   ┌──────────────────────────────────────────────┐  │
│  │             │ │   │ PREFRONTAL CORTEX   0.72  ████████████░░░░░░ │  │ ← 8 region bars
│  │ [frame]     │ │   │ AMYGDALA            0.88  ████████████████░░ │  │    each animated
│  │             │ │   │ NUCLEUS ACCUMBENS   0.61  ██████████░░░░░░░░ │  │
│  │ ▶ 00:03/47 │ │   │ AUDITORY CORTEX     0.94  ██████████████████░ │  │
│  └─────────────┘ │   │ VISUAL CORTEX V4    0.83  ██████████████░░░░ │  │
│                   │   │ FUSIFORM FACE      0.45  ███████░░░░░░░░░░░ │  │
│  ACTIVE EXT.:     │   │ BROCA'S AREA       0.77  █████████████░░░░░ │  │
│  ✓ ColorGrading   │   │ MIRROR NEURONS     0.38  ██████░░░░░░░░░░░░ │  │
│  ✓ VisualRhythm   │   └──────────────────────────────────────────────┘  │
│  ✓ Face           │                                                      │
│  ⟳ TribeV2(3/8)  │   CURRENT FRAME SIGNALS:                             │
│  ✓ Loudness       │   Temp: 6800K  Sat: 0.74  Bright: 0.8              │
│                   │   LUFS: -8.2   WPM: 187    Cut: 3.2/s  Motion: HIGH │
├───────────────────┴──────────────────────────────────────────────────────┤
│  TIMELINE [0s──────────────────────────────────────────────────────47s]  │ ← Horizontal scroll
│  ████████████████▓▓▓████████████████░░░░░░███░░░░░░██████████████████    │    height: 48px
│  [hook zone ◀]   [mid slump]      [ret drop]          [CTA zone]         │
│  ──────────────────────────────────────────────────────────────────────  │
│  Progress: 67% ███████████████░░░░░░   ETA: 2m 14s   [▶ Play Analysis]   │
└──────────────────────────────────────────────────────────────────────────┘
```

**Mobile Layout (< 640px):**
```
┌─────────────────┐
│ ⬡ VB  [≡] Stop │
├─────────────────┤
│ [Frame preview] │ ← 100% width, short
├─────────────────┤
│ BRAIN MAP       │ ← Accordion, collapsed by default
│ PREFRONTAL 0.72 │
│ AMYGDALA  0.88  │ ← Compact bars, no animation
│ ...             │
├─────────────────┤
│ SIGNALS         │ ← 2-col grid for values
│ Temp: 6800K     │
│ Sat: 0.74       │
├─────────────────┤
│ TIMELINE        │ ← Horizontally scrollable
│ Progress: 67%   │
└─────────────────┘
```

**Component Specs:**

| Component | Props | States |
|---|---|---|
| `VideoPreview` | `src`, `currentTime`, `playing`, `onSeek`, `onPlayPause` | loading, playing, paused, complete |
| `BrainMapViewer` | `activations[]`, `isLive`, `animationSpeed` | live-updating, static, empty |
| `BrainRegionBar` | `name`, `label`, `score`, `color`, `icon` | normal, pulsing (live), empty |
| `FrameSignals` | `signals{}`, `schema` | populated, partial, empty |
| `ExtractorStatus` | `extractors[]` | pending, running, done, degraded, failed |
| `TimelineHeatmap` | `segments[]`, `duration`, `onClick` | empty, populated, playing |
| `ProgressBar` | `percent`, `eta`, `color` | determinate, indeterminate, complete |

---

### Screen 3: Anatomy Report

**Path:** `/report/[sessionId]`

**Sections (in order, scrollable):**

1. **Viral Score** — large display number + archetype label + score bar
2. **Hook Anatomy** — first 3 seconds analyzed frame-by-frame with timestamps
3. **Color Grading Fingerprint** — LUT style badge, temperature/saturation/contrast gauges
4. **Audio Blueprint** — LUFS meter, BPM badge, key, drop markers on waveform
5. **Replication Parameters Table** — scrollable table with parameter, value, tolerance, brain target
6. **Actions** — Copy JSON, Export PDF, Compare buttons (sticky bottom on mobile)

**Mobile:** All sections collapsible. Replication table horizontally scrollable. Action buttons sticky at bottom.

**Component Specs:**

| Component | Props |
|---|---|
| `ViralScoreCard` | `score`, `maxScore`, `archetype`, `color` |
| `HookAnatomy` | `segments[]` (each: timestamp, description, brain_region, intensity) |
| `ColorGradingFingerprint` | `lut_style`, `temp`, `saturation`, `contrast`, `histogram[]` |
| `AudioBlueprint` | `lufs`, `wpm`, `bpm`, `key`, `drops[]`, `waveform[]` |
| `ReplicationTable` | `params[]` (each: name, target, tolerance, brain_target, unit) |
| `ParameterExporter` | `onCopyJSON`, `onExportPDF`, `onCompare` |

---

### Screen 4: Compare View

**Path:** `/compare?sessionA=[id]&sessionB=[id]`

**Desktop:** Side-by-side with each session having its own brain bars + timeline overlay.
**Mobile:** Stacked vertically — Session A top, Session B bottom. Differences highlighted with badges.

**Component Specs:**

| Component | Props |
|---|---|
| `ComparePanel` | `sessionA`, `sessionB`, `differences[]` |
| `EngagementOverlay` | `timelineA[]`, `timelineB[]`, `duration` |

---

### Screen 5: Settings

**Path:** `/settings`

Sections:
- **GPU & Performance** — model precision toggle (FP16/INT8), VRAM limit slider, analysis mode
- **Extractors** — toggle list with descriptions
- **Brain Mapping** — inline JSON editor with validation, reset button
- **Storage** — session retention slider, auto-export toggles
- **Model Paths** — path inputs + [Check] button per model

**Mobile:** All sections in an accordion. Sliders full-width.

---

## Screen Specifications Summary

| Aspect | Desktop (≥1024) | Tablet (640–1023) | Mobile (<640) |
|---|---|---|---|
| Navigation | Top bar + sidebar | Top bar + hamburger | Bottom tab bar |
| Upload zone | Centered, 600px max | Full width, 200px h | Full width, 180px h |
| Brain map | Side panel, always visible | Below video, 50% width | Accordion, collapsed |
| Session list | 3-column grid | 2-column grid | Single column |
| Timeline | Full width | Full width | Horizontally scrollable |
| Report sections | 2-column grid | Single column | Single column + accordion |
| Compare | Side-by-side | Side-by-side (narrow) | Stacked |
| Settings | Single page | Single page, wider inputs | Accordion sections |
| Font size | Body: 14px | Body: 14px | Body: 16px (readability) |

---

## Standard Component API

All components follow this contract:

```tsx
interface BaseComponentProps {
  className?: string;          // For external styling overrides
  style?: React.CSSProperties; // For inline style overrides
  ariaLabel?: string;          // Accessibility label
  testId?: string;             // For E2E testing
  loading?: boolean;           // Skeleton state
  disabled?: boolean;          // Disabled/greyed out
  error?: string | null;       // Error state with message
}
```

All data-fetching components follow:
```tsx
interface DataComponentProps<T> {
  data: T | null;
  isLoading: boolean;
  error: Error | null;
  onRetry?: () => void;
}
```

---

## Animation & Motion Spec

```css
/* Tailwind-compatible animation config */
:root {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --duration-fast: 150ms;
  --duration-normal: 250ms;
  --duration-slow: 400ms;
}

@keyframes pulse-glow {
  0%, 100% { box-shadow: 0 0 8px rgba(0,229,255,0.2); }
  50% { box-shadow: 0 0 20px rgba(0,229,255,0.4); }
}

@keyframes skeleton-shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## NextJS Component Tree

```
pages/
├── index.jsx                → Home / Session Manager
├── analysis/[id].jsx        → Active Analysis View
├── report/[id].jsx          → Anatomy Report
├── compare.jsx              → Compare View
└── settings.jsx             → Settings

components/
├── layout/
│   ├── Layout.jsx           → Responsive shell (header + nav + content)
│   ├── Header.jsx           → Logo, nav links, VRAM gauge
│   ├── MobileNav.jsx        → Bottom tab bar (phone) / hamburger menu
│   └── Sidebar.jsx          → Desktop + tablet sidebar nav
├── home/
│   ├── VideoUploader.jsx    → Drop zone + URL input
│   ├── ModeSelector.jsx     → Hybrid/Live/Deep radio group
│   └── SessionCard.jsx      → Recent session thumbnail card
├── analysis/
│   ├── VideoPreview.jsx     → Video player with seek controls
│   ├── BrainMapViewer.jsx   → 8 animated brain region bars
│   ├── BrainRegionBar.jsx   → Single animated bar (reusable)
│   ├── FrameSignals.jsx     → Current frame signal values
│   ├── ExtractorStatus.jsx  → Per-extractor status list
│   ├── TimelineHeatmap.jsx  → Interactive engagement timeline
│   └── ProgressBar.jsx      → Analysis progress with ETA
├── report/
│   ├── ViralScoreCard.jsx   → Big score display + archetype
│   ├── HookAnatomy.jsx      → Frame-by-frame hook breakdown
│   ├── ColorGradingFingerprint.jsx → LUT + color analysis
│   ├── AudioBlueprint.jsx   → Audio metrics + waveform
│   ├── ReplicationTable.jsx → Parameters table with copy
│   └── ParameterExporter.jsx→ Copy/Export/Compare buttons
├── compare/
│   └── ComparePanel.jsx     → Side-by-side comparison
├── settings/
│   └── SettingsPanel.jsx    → All settings grouped by section
├── shared/
│   ├── VRAMGauge.jsx        → VRAM usage gauge (reused everywhere)
│   ├── Toast.jsx            → Notification toast system
│   ├── Modal.jsx            → Reusable modal with backdrop
│   ├── SkeletonLoader.jsx   → Skeleton loading placeholder
│   ├── EmptyState.jsx       → Empty state with illustration
│   └── ErrorBoundary.jsx    → React error boundary
├── ui/
│   ├── Button.jsx           → Primary/secondary/ghost/danger variants
│   ├── Toggle.jsx           → Toggle switch
│   ├── Slider.jsx           → Range slider
│   ├── Select.jsx           → Dropdown select
│   ├── Input.jsx            → Text input
│   ├── Badge.jsx            → Status badge (green/yellow/red/gray)
│   └── Accordion.jsx        → Collapsible section

store/
└── analysisStore.js         → Zustand: session, activations, extractors, vram, ui state
```

## Zustand Store Schema

```typescript
interface AnalysisStore {
  // Active analysis state
  currentSession: Session | null;
  activations: Record<string, number>;       // brain region → score
  extractors: Record<string, ExtractorState>; // name → status
  signals: Record<string, number | string>;   // current frame signals
  vram: { used: number; total: number; free: number };
  progress: { percent: number; eta: string };
  
  // UI state
  isLive: boolean;
  analysisMode: 'hybrid' | 'live' | 'deep';
  currentTime: number;                       // video time in seconds
  
  // Actions
  setSession: (session: Session) => void;
  updateActivations: (activations: Record<string, number>) => void;
  updateExtractor: (name: string, state: Partial<ExtractorState>) => void;
  updateSignals: (signals: Record<string, number | string>) => void;
  setVRAM: (vram: { used: number; total: number }) => void;
  setProgress: (percent: number, eta: string) => void;
  reset: () => void;
}
```