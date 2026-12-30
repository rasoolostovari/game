<div align="center">

# 🏎️ SHABGARD: Neon Highway (بزرگراه نئونی)

**Cyberpunk Arcade Highway Racer on a Custom 60–120 FPS HTML5 Canvas Engine**

*بازی اتومبیل‌رانی آرکید سایبرپانک با موتور گرافیکی اختصاصی بدون فریم‌ورک، اتساع زمان، هک EMP، داشبورد تله‌متری و خروجی دسکتاپ/PWA*

![HTML5 Canvas](https://img.shields.io/badge/Engine-Custom_HTML5_Canvas-e34f26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/Code-Vanilla_ES6+-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Electron](https://img.shields.io/badge/Desktop-Electron_44_%2B_C%23_Launcher-47848f?style=flat-square&logo=electron&logoColor=white)
![PWA](https://img.shields.io/badge/Web-PWA_Ready-5a0fc8?style=flat-square&logo=pwa&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)

</div>

---

## 📖 Overview | معرفی پروژه

**SHABGARD: Neon Highway (گشت شبانه / بزرگراه نئونی)** is a cyberpunk arcade highway racer developed from scratch using a custom **HTML5 Canvas API** engine (no external game framework), targeting **60–120 FPS** desktop rasterization. It runs directly in modern browsers as a **PWA**, or on Windows via the **C# launcher (`NeonHighway.exe`)** and **Electron** packaging.

این پروژه به عنوان پروژه پایانی درس **مبانی بازی‌سازی (Game Design Fundamentals)** توسعه داده شده و شامل نسخه‌ی توسعه‌یافته با مودهای جدید، سیستم تیونینگ، ویدیوهای سینماتیک و داشبورد فرماندهی سه‌ستونه است.

> [!NOTE]
> This repository contains the **latest, expanded edition** (including `expanded-modes.js`, `arena-modes.js`, `cinematics.js`, tuning system, and mode stingers). An earlier pre-expansion snapshot lives at [`rasoolostovari/bazi`](https://github.com/rasoolostovari/bazi).

---

## 🚀 Key Features | ویژگی‌های شاخص

- **Cyber Abilities (قابلیت‌های سایبری):**
  - **Bullet-Time Slowmo (`SHIFT`)**: Slows world time to 35% while preserving 72% steering responsiveness for tight overtakes.
  - **Cyber EMP Pulse (`E`)**: Releases a neon shockwave that pushes nearby traffic aside and disables police interceptors for 4.5 seconds.
- **Expanded Game Modes, Arena & Tuning (`js/expanded-modes.js`, `js/arena-modes.js`, `js/serious-mode.js`)**: Multiple gameplay modes, serious/arena challenges, and vehicle tuning options.
- **Cinematics & Mode Stingers (`js/cinematics.js`)**: Widescreen intro/outro video player and NFS Most Wanted–style mode stingers.
- **3-Column Command Dashboard & Cockpit Telemetry**: Analog tachometer (0–8500 RPM, 7-speed gear indicator), live navigation radar, lateral G-Force meter, and active mission tracker.
- **Anti-Overlap Traffic AI & Police Flanking (`js/traffic.js`)**: Elastic repulsion pass preventing overlapping vehicles, plus tactical flanking police AI at higher Heat levels.
- **Procedural Web Audio Synthesizer (`js/audio.js`)**: Real-time 124 BPM synthwave soundtrack in D minor and RPM-synced sawtooth engine synthesis without heavy MP3 assets.
- **Dynamic Weather & Atmosphere**: Cyber Night, Rain (wet asphalt & reflections), and Sunset palettes.
- **Cross-Surface Delivery**: Play via browser/PWA (`manifest.json`, `sw.js`), `Play-Game.bat`, C# native launcher (`Launcher.cs` / `NeonHighway.exe`), or Electron (`electron-main.js`).

---

## 👥 Development Team | اعضای تیم توسعه

| # | Name | Role | Focus & Modules |
| :---: | :--- | :--- | :--- |
| 1 | **Rasool Ostovari (رسول استواری)** | Lead Engine Architect | Game loop architecture, state management, slowmo & EMP systems, integration & testing (`game.js`, `index.html`) |
| 2 | **Ehsan Kazemi (احسان کاظمی)** | Physics & Desktop Engineer | Vehicle physics, acceleration/braking, desktop controls, C# launcher & Electron packaging (`Launcher.cs`, `package.json`) |
| 3 | **Maryam Nazemsadat (مریم ناظم‌سادات)** | Graphics, Shaders & VFX | Neon rendering, shadows, smoke/rain particles, EMP shockwaves & glassmorphism UI (`particles.js`, `cars.js`, `css/`) |
| 4 | **Haniyeh Kaviani (هانیه کاویانی)** | AI, Audio & Gameplay Engineer | Anti-overlap traffic AI, police pursuit flanking, Web Audio synth & mission system (`traffic.js`, `audio.js`, `missions.js`) |

---

## 🎮 Controls | کلیدهای کنترل

| Key | Action |
| :---: | :--- |
| <kbd>W</kbd> / <kbd>▲</kbd> | Accelerate |
| <kbd>S</kbd> / <kbd>▼</kbd> | Brake |
| <kbd>A</kbd> / <kbd>D</kbd> or <kbd>◄</kbd> / <kbd>►</kbd> | Steer left / right |
| <kbd>SPACE</kbd> | Nitro boost |
| <kbd>SHIFT</kbd> | Bullet-Time Slowmo |
| <kbd>E</kbd> | Cyber EMP pulse |
| <kbd>C</kbd> | Switch camera (2D / 3D / First-Person) |
| <kbd>H</kbd> | Horn (prompt traffic ahead to change lane) |
| <kbd>P</kbd> / <kbd>ESC</kbd> | Pause |
| <kbd>M</kbd> | Toggle audio / music |

---

## 📁 Project Structure

```text
game/
├── index.html                  # Main 3-column command dashboard & game canvas
├── gdd.html / presentation.html# Interactive HTML GDD & presentation decks
├── js/
│   ├── game.js                 # Core game loop & state management
│   ├── cars.js                 # Vehicle rendering & definitions
│   ├── traffic.js              # Anti-overlap traffic & flanking police AI
│   ├── particles.js            # Neon VFX, rain, smoke & EMP shockwaves
│   ├── audio.js                # Procedural Web Audio synthwave & engine sound
│   ├── missions.js             # Mission & progression system
│   ├── serious-mode.js         # Serious gameplay mode
│   ├── expanded-modes.js       # Expanded game modes & tuning system
│   ├── arena-modes.js          # Arena challenge modes
│   ├── cinematics.js           # Intro/outro cinematics & mode stingers
│   └── sim-utils.js            # Simulation math & utilities
├── css/                        # Glassmorphism & responsive styles
├── assets/ / public/ / src/    # Media, cover art & runtime assets
├── docs/screenshots/           # Version screenshots
├── server.js                   # Local HTTP server
├── electron-main.js            # Electron desktop entry point
├── Launcher.cs / NeonHighway.exe # Windows C# launcher
├── server.test.js / sim-utils.test.js # Node built-in test suites
├── manifest.json / sw.js       # PWA manifest & service worker
└── GDD_Neon_Highway.* / PROJECT_REPORT.md / SPRINT2_ROADMAP.* # Project docs
```

---

## 💻 Getting Started | نحوه اجرا

### Option 1 — Local Server (Recommended)
```bash
npm install
npm start
```

### Option 2 — Direct Browser / Windows Launcher
- Open `index.html` in a modern browser (Chrome, Edge, Brave, Firefox), **or** run `Play-Game.bat` / `NeonHighway.exe`.

### Checks, Tests & Desktop Packaging
```bash
npm test      # Run server.test.js & sim-utils.test.js via node --test
npm run lint  # Syntax check across all JS engine modules
npm run pack  # Package Windows x64 Electron executable to dist/
```

---

## 📄 Project Documentation

- **Game Design Document (GDD):** [GDD_Neon_Highway.md](GDD_Neon_Highway.md) · [GDD_SHABGARD_Neon_Highway.pdf](GDD_SHABGARD_Neon_Highway.pdf) · [GDD_Neon_Highway.docx](GDD_Neon_Highway.docx)
- **Final Project Report:** [PROJECT_REPORT.md](PROJECT_REPORT.md)
- **Sprint 2 & Team Roadmaps:** [SPRINT2_ROADMAP.md](SPRINT2_ROADMAP.md) · [TEAM_ROADMAP.md](TEAM_ROADMAP.md)
- **Presentations:** [PRESENTATION_15MIN.md](PRESENTATION_15MIN.md) · [Presentation_20min_SHABGARD.pdf](Presentation_20min_SHABGARD.pdf)

---

## License

MIT — declared in `package.json`. Authors: Rasool Ostovari, Ehsan Kazemi, Maryam Nazemsadat, Haniyeh Kaviani.
