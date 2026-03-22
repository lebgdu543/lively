# Kick Stream Wait Screen — Build Tracker
**Target:** Lively Wallpaper-compatible HTML application (web wallpaper type)
**Stack:** HTML5 + CSS3 + Vanilla JS (Web Audio API, Canvas API)

> Lively Wallpaper supports HTML files natively as "Web" type wallpapers.
> This gives us full audio, animation, and interactivity support with zero install friction.

---

## STEPS

- [x] **STEP 1** — Create `update.md` (this file)
- [x] **STEP 2** — Project structure + `LivelyInfo.json` + `LivelyProperties.json`
- [x] **STEP 3** — Core HTML shell: layout, CSS variables, font imports, z-layer structure
- [x] **STEP 4** — Audio visualizer (Web Audio API — 3 styles: Neon Ring, Decibel Pulse, Kick Classic)
- [x] **STEP 5** — Timer system (countdown ring + indefinite pulse mode + completion flash)
- [x] **STEP 6** — Status text system (presets dropdown + custom input + typewriter animation)
- [x] **STEP 7** — Background gradient fallback + video element + vignette overlay
- [x] **STEP 8** — Control panel (auto-hide, mouse proximity reveal, keyboard shortcuts)
- [x] **STEP 9** — Lively Properties wiring (`livelyPropertyListener` + `livelyWallpaperPlaybackChanged`)
- [x] **STEP 10** — Polish: clock, scan lines, glow effects, edge cases, demo mode audio
- [x] **STEP 11** — README with hotkeys, install guide, final file tree

---

## SUCCESS CRITERIA

1. `index.html` opens standalone in browser and looks correct
2. Folder dragged into Lively Wallpaper → auto-detected as wallpaper
3. Lively properties panel shows text/timer controls
4. Audio visualizer reacts to system audio (when page has mic/audio permissions)
5. Timer countdown animates the circular ring correctly
6. "Be Back Soon" pulse shows when timer is disabled
7. Control panel hides/reveals on mouse proximity

---

## FILE TREE (target)

```
KickWaitScreen_v1.0/
├── index.html              ← Main application
├── LivelyInfo.json         ← Lively Wallpaper metadata
├── LivelyProperties.json   ← Lively settings panel config
├── config.json             ← Default user settings
├── README.md               ← Hotkeys + install guide
└── assets/
    ├── fonts/              ← Self-hosted fonts (fallback)
    └── default_bg.mp4      ← Placeholder (user replaces)
```
