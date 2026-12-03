<!-- ========================================================================================= -->
<!--                         TIMO — PRECISION TIMEKEEPING & FOCUS STUDIO                       -->
<!-- ========================================================================================= -->

<div align="center">

  <!-- Bespoke Clean Minimal Animated Horological Hero Banner -->
  <a href="https://github.com/Cell1991/Timer">
    <img src="./docs/assets/hero-banner.svg" alt="timo — Precision Timekeeping & 100-Sound Ambient Focus Studio" width="100%" />
  </a>

  <br/><br/>

  <!-- Minimalist Monochrome & Semantic Tech Stack Badges -->
  <p align="center">
    <img src="https://img.shields.io/badge/React-19.1-171717?style=flat-square&logo=react&logoColor=FFFFFF&labelColor=262626" alt="React 19" />
    <img src="https://img.shields.io/badge/TypeScript-5.8-171717?style=flat-square&logo=typescript&logoColor=FFFFFF&labelColor=262626" alt="TypeScript 5.8" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-4.1-171717?style=flat-square&logo=tailwindcss&logoColor=FFFFFF&labelColor=262626" alt="Tailwind CSS 4" />
    <img src="https://img.shields.io/badge/Framer_Motion-14-171717?style=flat-square&logo=framer&logoColor=FFFFFF&labelColor=262626" alt="Framer Motion" />
    <img src="https://img.shields.io/badge/Zustand-5.0-171717?style=flat-square&labelColor=262626" alt="Zustand 5" />
    <img src="https://img.shields.io/badge/Howler_%2B_Web_Audio-100_Sounds-6366F1?style=flat-square&labelColor=171717" alt="100-Sound Acoustic Engine" />
    <img src="https://img.shields.io/badge/Electron-45-0284C7?style=flat-square&logo=electron&logoColor=FFFFFF&labelColor=171717" alt="Electron 45 Desktop" />
    <img src="https://img.shields.io/badge/Express_5_%2B_MongoDB-Offline--First-059669?style=flat-square&logo=mongodb&logoColor=FFFFFF&labelColor=171717" alt="Express 5 + MongoDB" />
    <img src="https://img.shields.io/badge/Vitest-8%2F8_Passing-171717?style=flat-square&logo=vitest&logoColor=FFFFFF&labelColor=262626" alt="Vitest Passing" />
  </p>

  <br/>

  <strong>
    A Swiss-minimal focus instrument designed for uninterrupted deep work — uniting a drift-free 60 FPS wall-clock engine, five independent concurrent timer modes, a 100-layer hybrid ambient soundscape studio, and always-on-top Picture-in-Picture &amp; Electron desktop widgets.
  </strong>

  <br/><br/>

  <!-- Interactive Table of Contents — 6 Clickable Gallery Cards (2 × 3 Grid) -->
  <p align="center">
    <a href="#01-core-capabilities"><img src="./docs/assets/nav-01.svg" alt="01. Core Pillars & Craft" width="32%" /></a>
    <a href="#02-five-focus-modes"><img src="./docs/assets/nav-02.svg" alt="02. Five Focus Modes" width="32%" /></a>
    <a href="#03-acoustic-studio"><img src="./docs/assets/nav-03.svg" alt="03. 100-Sound Studio" width="32%" /></a>
  </p>
  <p align="center">
    <a href="#04-system-topology"><img src="./docs/assets/nav-04.svg" alt="04. System Topology" width="32%" /></a>
    <a href="#05-quick-start-and-api"><img src="./docs/assets/nav-05.svg" alt="05. Quick Start & REST" width="32%" /></a>
    <a href="#06-repository-and-tests"><img src="./docs/assets/nav-06.svg" alt="06. Code Tree & Tests" width="32%" /></a>
  </p>

</div>

<br/>

---

<!-- ========================================================================================= -->
<!--                         01. CORE CAPABILITIES & DESIGN CRAFT                              -->
<!-- ========================================================================================= -->

<a id="01-core-capabilities"></a>
<div align="center">
  <img src="./docs/assets/sec-01.svg" alt="01 // Core Capabilities & Design Craft" width="100%" />
  <br/><br/>
  <img src="./docs/assets/bento-features.svg" alt="timo Six Foundational Pillars Bento Matrix" width="100%" />
</div>

<br/>

| Architectural Pillar | Design &amp; Engineering Implementation |
| :--- | :--- |
| **Drift-Free Wall-Clock Engine**<br/><sub>`src/core/clock.ts` · `src/hooks/useClockTick.ts`</sub> | Computes elapsed and remaining time strictly from `Date.now()` wall-clock deltas rather than tick counters — driving smooth **60 FPS `requestAnimationFrame`** visibly, guarded by a **1s background fallback** and instant `visibilitychange` / `focus` resynchronization. |
| **Machined Precision Dial UI**<br/><sub>`src/components/TimerDisplay.tsx`</sub> | Concentric SVG horology crafted on `#FAFAFA` alabaster canvas with a recessed machined groove, **60 precision dial tick marks**, obsidian sweep gradient (`#A3A3A3 → #171717`), breathing leading tip orb, and looping completion ripple aura. |
| **100-Sound Acoustic Studio**<br/><sub>`src/services/soundEngine.ts` · `src/components/AmbientBar.tsx`</sub> | Docked vertical soundwave rail expanding into a multi-layer mixer combining **71 gapless Howler.js recordings** and **29 real-time Web Audio API studio synthesizers** routed through a shared **2.8s warm stereo convolution hall reverb**. |
| **Dual Floating Mini-Timer**<br/><sub>`src/services/pipManager.ts` · `electron/main.cjs`</sub> | Detaches into a native **Document Picture-in-Picture** window (`268×84px` via React `createPortal`, with popup fallback) on the web, or a **frameless transparent always-on-top Electron pill** (`276×88px`, toggled globally via `Ctrl/Cmd + Shift + T`). |
| **Natural Bilingual Time Parser**<br/><sub>`parseDurationInput()` · EN + TH</sub> | Click the dial or floating Pomodoro counters directly to type durations in natural shorthand — supporting minutes, `MM:SS`, `HH:MM:SS`, `M.SS` dot shorthand, English units (`1m 30s`), and Thai units (`10 วิ`, `5 นาที`, `1 ชม.`). |
| **Offline-First Persistence &amp; Coach**<br/><sub>`repository.ts` · `coach.ts` · `server/index.mjs`</sub> | Instant zero-latency `localStorage` persistence hydrated seamlessly against an Express 5 + MongoDB backend, paired with pure heuristic **Focus Score (`0–100`)**, **Focus Coach**, and **Daily Worklog** analytics engines. |

<br/>

---

<!-- ========================================================================================= -->
<!--                         02. FIVE CONCURRENT FOCUS MODES                                   -->
<!-- ========================================================================================= -->

<a id="02-five-focus-modes"></a>
<div align="center">
  <img src="./docs/assets/sec-02.svg" alt="02 // Five Concurrent Focus Modes" width="100%" />
  <br/><br/>
  <img src="./docs/assets/timer-modes-showcase.svg" alt="Five Horological Focus Modes Showcase" width="100%" />
</div>

<br/>

Each mode maintains an **isolated runtime slot** inside `useTimerStore` (`modeStates`). Switching tabs with the spring-animated mode pill never resets an active session — background countdowns continue ticking and complete accurately on schedule.

| Mode | Accent Ring | Presets &amp; Configuration | Signature Behavior |
| :--- | :--- | :--- | :--- |
| **Timer** (`focus`) | Obsidian `#171717` | `5m` · `15m` · `25m` · `45m` · `60m` + `±5m` / `±10s` steppers | Click-to-edit inline duration up to 180 min, gradient progress arc, and harmonic completion chime. |
| **Pomodoro** (`pomodoro`) | Obsidian · Emerald `#059669` · Sky `#0284C7` | `25 / 5` · `50 / 10` + floating inline Focus / Break / Long controls | Automated 4-round **Focus → Short Break → Long Break** cycle with round indicator dots and zero-shift floating editors. |
| **Interval** (`interval`) | Amber `#F59E0B` · Emerald `#059669` | `45s / 15s × 8` · `30s / 10s × 10` · `20m / 5m × 4` | Multi-round Work / Rest sprint engine with automatic phase progression and transition audio cues. |
| **Stopwatch** (`flow`) | Obsidian `#171717` · Sky `#0284C7` | Open-ended count-up flow timer | 1-second hardware-accelerated orbital dot, split/total **Lap Recording**, and one-click session completion logging. |
| **Sleep** (`sleep`) | Indigo `#6366F1` | `15m` · `30m` · `45m` · `60m` · `90m` | Automatically ramps active ambient soundscape volume smoothly down to silence across the **final 30 seconds**. |

<br/>

---

<!-- ========================================================================================= -->
<!--                         03. 100-SOUND AMBIENT ACOUSTIC STUDIO                             -->
<!-- ========================================================================================= -->

<a id="03-acoustic-studio"></a>
<div align="center">
  <img src="./docs/assets/sec-03.svg" alt="03 // 100-Sound Ambient Acoustic Studio" width="100%" />
  <br/><br/>
  <img src="./docs/assets/soundscape-studio.svg" alt="Hybrid Acoustic Engine & 100-Sound Catalog Breakdown" width="100%" />
</div>

<br/>

The studio sidebar (`AmbientBar.tsx`) docks unobtrusively on the left rail, displaying a minimalist soundwave icon when idle or compact active-layer volume badges when playing. Expand it to search, filter by category, balance individual sliders (`5%–100%`), trigger curated one-click atmospheres, or save custom multi-sound presets directly to MongoDB.

| Category | Count | Engine Mix | Representative Sound Layers |
| :--- | :---: | :---: | :--- |
| **Instruments &amp; Frequencies** | `23` | `2 File · 21 Synth` | Singing Bowl, Wind Chimes, Soft Piano, Lo-Fi Rhodes, Kalimba, Handpan Drum, Celtic Harp, Zen Koto, Cello Drone, 432–852Hz Solfeggio Pads |
| **Focus &amp; Noise** | `14` | `8 File · 6 Synth` | White / Pink / Brown / Green / Blue / Violet Noise, Binaural Alpha · Theta · Beta · Delta · Gamma, Warm Tape Hiss, Deep Sub Hum, Space Drone |
| **Nature** | `14` | `14 File` | Ocean Waves, Flowing River, Waterfall, Campfire, Gentle Wind, Wind in Trees, Tropical Jungle, Underwater, Snow / Gravel / Autumn Steps, Night Village |
| **Travel &amp; Places** | `14` | `14 File` | Train Cabin, Distant Train, Airplane Cabin, Subway Station, Cozy Cafe, Quiet Library, Quiet Office, Bistro Ambience, Sailboat, Submarine |
| **Cozy &amp; Home** | `14` | `12 File · 2 Synth` | Vinyl Crackle, Mechanical Keys, Typewriter, Turning Pages, Wall Clock, Ceiling Fan, Simmering Kettle, Quiet Temple, Warm Hearth, Porch Breeze |
| **Animals** | `11` | `11 File` | Cat Purring, Forest Birds, Night Crickets, Pond Frogs, Whale Song, Night Owl, Seagulls, Meadow Bees, Distant Wolf, Woodpecker |
| **Rain &amp; Storm** | `10` | `10 File` | Light Rain, Heavy Rain, Rain on Window, Rain on Leaves, Rain on Tent, Rain on Car, Rain Umbrella, Soft Thunder, Water Droplets, Car Wipers |

<details>
<summary><strong>Explore the 8 Curated One-Click Quick Mixes &amp; Web Audio DSP Architecture</strong></summary>

<br/>

#### Curated Quick Mixes (`CURATED_MIX_PRESETS`)
| Preset Name | Layer Composition |
| :--- | :--- |
| **Rainy Cafe** | Rain on Window `45%` · Cozy Cafe `40%` · Soft Piano `30%` |
| **Deep Focus** | Brown Noise `50%` · Alpha Focus `30%` · Quiet Library `25%` |
| **Forest Night** | Campfire `50%` · Night Crickets `40%` · Wind in Trees `35%` · Night Owl `25%` |
| **Cozy Cabin** | Campfire `55%` · Rain on Tent `45%` · Cat Purring `40%` · Soft Thunder `25%` |
| **Zen Garden** | Flowing River `45%` · Singing Bowl `35%` · Wind Chimes `30%` · Forest Birds `30%` |
| **Night Train** | Train Cabin `50%` · Light Rain `35%` · Warm Pad `25%` |
| **Ocean Calm** | Ocean Waves `55%` · Whale Song `30%` · Theta Calm `30%` |
| **Lo-Fi Study** | Lo-Fi Rhodes `45%` · Vinyl Crackle `35%` · Rain on Leaves `35%` |

#### Studio-Grade Web Audio Synthesis Modes (`src/services/soundEngine.ts`)
- **`noise`**: 3-second stereo pink/brown-weighted procedural noise buffers sculpted through configurable `BiquadFilterNode` (`lowpass` / `bandpass` / `highpass`).
- **`pad`**: Stereo detuned (`±5.5 cents`) harmonic chorus oscillator pairs panned left/right with a slow `0.07 Hz` organic breathing filter LFO.
- **`chords`**: Generative `Cmaj9 → Am9 → Fmaj9 → G6add9` chord voicings with staggered strum timing, subtle overtone tines, and stereo spread for Felt Piano, Lo-Fi Rhodes, and Ambient Guitar.
- **`pluck`**: Acoustic mallet, harp, handpan, and bell modeling with realistic harmonic overtone ratios (`2.756×` for bells, sub-octave body warmth) and randomized pentatonic/scale motion.
- **Shared Stereo Hall Reverb**: Synthesized `2.8s` lowpass-damped stereo impulse response via `ConvolverNode` so synthesized instruments sit in one cohesive, warm acoustic space.

</details>

<br/>

---

<!-- ========================================================================================= -->
<!--                         04. SYSTEM TOPOLOGY & CROSS-SURFACE SYNC                          -->
<!-- ========================================================================================= -->

<a id="04-system-topology"></a>
<div align="center">
  <img src="./docs/assets/sec-04.svg" alt="04 // System Topology & Cross-Surface Sync" width="100%" />
  <br/><br/>
  <img src="./docs/assets/system-architecture.svg" alt="Full-Stack System Topology & Multi-Window Sync Architecture" width="100%" />
</div>

<br/>

> [!NOTE]
> **Multi-Window State Synchronization (`src/services/desktopSync.ts`)**
> The main workspace acts as the single authoritative clock host (`initMainSyncHost()`), broadcasting live Zustand snapshots over `BroadcastChannel('tempo-timer-sync')` to the frameless Electron widget window (`?view=widget`). Actions triggered on the floating pill (`startOrResume`, `pause`, `reset`, `completeCurrentSession`) dispatch back instantaneously while keeping audio playback unified on the main window.

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Frontend UI** | React 19 · TypeScript 5.8 · Tailwind CSS 4 · Framer Motion 14 · Lucide | Minimalist alabaster gallery workspace, spring mode transitions, concentric SVG dial, and collapsible acoustic studio. |
| **State &amp; Core** | Zustand 5 · Pure TS Core (`src/core/`) | Isolated per-mode runtime states, drift-free wall-clock calculations, natural duration parsing, Focus Score, and Coach heuristics. |
| **Audio Engine** | Howler.js 2.2 · Web Audio API | Lazy-loaded gapless audio loops, 29 real-time DSP synthesizers, shared convolution reverb, and harmonic completion chimes. |
| **Desktop Shell** | Electron 45 · Preload IPC Bridge | Frameless transparent always-on-top desktop pill (`276×88px`), persistent drag position, and global `CommandOrControl+Shift+T` hotkey. |
| **Backend &amp; DB** | Express 5 · Mongoose 9 · MongoDB | RESTful sync API (`:5102`, proxied via Vite `:5002/api`) storing `sessions`, `tasks`, `preferences`, and custom `sound_presets`. |

<br/>

---

<!-- ========================================================================================= -->
<!--                         05. QUICK START, INPUT SYNTAX & REST API                          -->
<!-- ========================================================================================= -->

<a id="05-quick-start-and-api"></a>
<div align="center">
  <img src="./docs/assets/sec-05.svg" alt="05 // Quick Start, Input Syntax & REST API" width="100%" />
</div>

<br/>

### Installation &amp; Development Workflows

**Prerequisites:** Node.js `v20+`, npm `v10+`, and optionally MongoDB (`127.0.0.1:27017` or Atlas URI via `.env`).

```bash
# 1. Clone the repository
git clone https://github.com/Cell1991/Timer.git
cd Timer

# 2. Install dependencies
npm install
```

Choose the runtime that fits your workflow:

```bash
# Full-Stack Web (Express API on :5102 + Vite Web UI on :5002)
npm run dev

# Web Frontend Only (works 100% offline with localStorage persistence)
npm run dev:web

# Electron Desktop App (Main Studio + Always-on-Top Floating Pill Widget)
npm run dev:electron

# Production Type-Check & Bundle Build
npm run build
```

> [!TIP]
> In **Electron Desktop** mode, press **`Ctrl + Shift + T`** (Windows/Linux) or **`Cmd + Shift + T`** (macOS) from any application to toggle the frameless floating timer pill. To connect a custom MongoDB instance, create a `.env` file with `MONGODB_URI=...` and `PORT=5102`.

<br/>

### Natural Duration Input Reference (`parseDurationInput`)

Click directly on the main clock display — or on any of the **Focus / Break / Long** Pomodoro counters — to enter custom durations using natural English or Thai notation (clamped cleanly between `1s` and `180m`):

| Input Format | Examples | Resolved Duration |
| :--- | :--- | :--- |
| **Whole / Decimal Minutes** | `25` · `1.5` | `25:00` · `01:30` |
| **Colon Notation** | `12:30` · `0:45` · `1:05:00` | `12m 30s` · `45s` · `65m 00s` |
| **Dot `M.SS` Shorthand** | `0.1` · `0.15` · `0.61` · `1.15` | `10s` · `15s` · `1m 01s` · `1m 15s` |
| **English Units** | `45s` · `1m 30s` · `1h 5m 10s` | `45s` · `1m 30s` · `65m 10s` |
| **Thai Units (ภาษาไทย)** | `10 วิ` · `10 วินาที` · `5 นาที` · `1 ชม.` | `10s` · `10s` · `5m 00s` · `60m 00s` |

<br/>

<details>
<summary><strong>REST API Specification — Express 5 + MongoDB (<code>http://localhost:5102/api</code>)</strong></summary>

<br/>

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Service health check and live MongoDB connection status. |
| `GET` | `/api/bootstrap` | Hydrates up to 500 recent `sessions`, all `tasks`, default `preferences`, and saved `soundPresets`. |
| `POST` | `/api/sessions` | Upsert a completed timer session record (with duration, interruptions, focus rating, and ambient mix used). |
| `DELETE` | `/api/sessions` | Clear all persisted session history records. |
| `POST` | `/api/tasks` | Create or upsert a focus task item with optional project tag and estimated minutes. |
| `PATCH` | `/api/tasks/:id` | Partially update task title, completion status, or metadata. |
| `DELETE` | `/api/tasks/:id` | Remove a task by unique ID. |
| `PUT` | `/api/preferences` | Persist timer durations, sound cues, master volume, mute state, and active multi-track `ambientMix`. |
| `GET` | `/api/presets` | Retrieve user-saved custom one-click ambient soundscape presets sorted by newest. |
| `POST` | `/api/presets` | Save or update a custom multi-sound mix preset. |
| `DELETE` | `/api/presets/:id` | Delete a saved custom ambient preset by ID. |

</details>

<br/>

---

<!-- ========================================================================================= -->
<!--                         06. REPOSITORY LAYOUT & VERIFICATION                              -->
<!-- ========================================================================================= -->

<a id="06-repository-and-tests"></a>
<div align="center">
  <img src="./docs/assets/sec-06.svg" alt="06 // Repository Layout & Verification" width="100%" />
</div>

<br/>

```text
Timer/
├── docs/
│   └── assets/                      # Bespoke Clean Minimal SVG visuals & architectural diagrams
│       ├── hero-banner.svg          # Animated horological centerpiece banner
│       ├── bento-features.svg       # Six foundational engineering pillars matrix
│       ├── timer-modes-showcase.svg # Five semantic focus mode dials showcase
│       ├── soundscape-studio.svg    # Hybrid audio DSP & 7-category 100-sound spectrum
│       ├── system-architecture.svg  # Full-stack Web / Electron / MongoDB topology
│       ├── nav-01.svg ... nav-06.svg# Interactive gallery navigation cards
│       ├── sec-01.svg ... sec-06.svg# Architectural numbered section headers
│       └── footer.svg               # Editorial horological colophon footer
├── electron/
│   ├── main.cjs                     # Electron 45 main process, frameless widget & global shortcut
│   └── preload.cjs                  # Context-isolated IPC bridge (window.tempoDesktop)
├── public/
│   ├── favicon.svg                  # Minimalist monochrome brand icon
│   └── sounds/                      # 71 curated gapless ambient audio assets (MP3 / WAV)
├── server/
│   ├── index.mjs                    # Express 5 REST API server (:5102)
│   └── models.mjs                   # Mongoose 9 schemas (sessions, tasks, preferences, sound_presets)
├── src/
│   ├── components/
│   │   ├── AmbientBar.tsx           # Collapsible left soundscape studio & docked soundwave rail
│   │   ├── AmbientIcons.tsx         # Custom iconography for all 100 ambient sound layers
│   │   ├── DesktopWidgetView.tsx    # Frameless transparent always-on-top Electron pill UI
│   │   ├── FloatingPipView.tsx      # Web Document Picture-in-Picture portal view
│   │   ├── InsightsDrawer.tsx       # Focus analytics & daily worklog drawer
│   │   ├── ModeSelector.tsx         # Spring-animated pill mode selector
│   │   ├── TaskQuickInput.tsx       # Quick task tagging input
│   │   ├── TimerDisplay.tsx         # Concentric 60-tick dial, inline editors & lap display
│   │   └── TimoLogo.tsx             # Hand-drawn organic 'timo' vector wordmark
│   ├── core/
│   │   ├── ambientCatalog.ts        # 100-sound catalog (7 categories) & 8 curated mix presets
│   │   ├── clock.ts                 # Drift-free wall-clock engine & EN/TH duration parser
│   │   ├── core.test.ts             # Vitest unit test suite
│   │   ├── eventBus.ts              # Typed internal event bus
│   │   ├── types.ts                 # Core domain interfaces
│   │   ├── intelligence/
│   │   │   ├── coach.ts             # Heuristic Focus Score (0–100) & Focus Coach engine
│   │   │   └── worklog.ts           # Daily worklog aggregator by task & session
│   │   └── storage/
│   │       └── repository.ts        # Offline-first localStorage persistence layer
│   ├── hooks/
│   │   └── useClockTick.ts          # 60 FPS rAF + background countdown & 30s sleep fade hook
│   ├── services/
│   │   ├── apiClient.ts             # Resilient REST client with automatic offline fallback
│   │   ├── desktopSync.ts           # BroadcastChannel multi-window real-time sync host/client
│   │   ├── pipManager.ts            # Document Picture-in-Picture & popup fallback manager
│   │   └── soundEngine.ts           # Howler.js + Web Audio DSP + 2.8s convolution hall reverb
│   ├── store/
│   │   └── useTimerStore.ts         # Zustand 5 store with isolated concurrent modeStates
│   ├── App.tsx                      # Root workspace layout
│   ├── index.css                    # Tailwind CSS 4 tokens, tabular mono & minimal sliders
│   └── main.tsx                     # Dual entrypoint (Workspace vs ?view=widget)
├── index.html                       # Typography setup (Inter, Noto Sans Thai, JetBrains Mono)
├── vite.config.ts                   # Vite 7 strictPort :5002 & /api proxy to :5102
└── package.json                     # Scripts & dependencies
```

<br/>

### Automated Verification

Execute the Vitest unit test suite covering drift-free wall-clock math, English/Thai duration parsing, Focus Score heuristics, Coach recommendations, and Daily Worklog aggregation:

```bash
npm test
```

```text
 ✓ src/core/core.test.ts (8 tests) 6ms

 Test Files  1 passed (1)
      Tests  8 passed (8)
```

Verify TypeScript strict compilation and production bundling:

```bash
npm run build
```

<br/>

---

<!-- ========================================================================================= -->
<!--                                     COLOPHON // FOOTER                                    -->
<!-- ========================================================================================= -->

<div align="center">

  <p align="center">
    <a href="https://github.com/Cell1991" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-Cell1991-171717?style=flat-square&logo=github&logoColor=FFFFFF&labelColor=262626" alt="GitHub Profile" />
    </a>
    &nbsp;
    <a href="mailto:celleb1991@gmail.com">
      <img src="https://img.shields.io/badge/Email-celleb1991%40gmail.com-171717?style=flat-square&logo=gmail&logoColor=FFFFFF&labelColor=262626" alt="Email" />
    </a>
    &nbsp;
    <a href="https://github.com/Cell1991/Timer/issues">
      <img src="https://img.shields.io/badge/Issues-Feedback_%26_Ideas-FAFAFA?style=flat-square&logo=github&logoColor=171717&labelColor=E4E4E7" alt="Issues" />
    </a>
  </p>

  <br/>

  <a href="https://github.com/Cell1991/Timer">
    <img src="./docs/assets/footer.svg" alt="timo — Crafted by Thanaphat Chichu (@Cell1991)" width="100%" />
  </a>

</div>
