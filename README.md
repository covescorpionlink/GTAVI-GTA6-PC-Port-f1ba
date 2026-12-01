<div align="center">

# GTA6-KytyPS5-GTA-6

### A dedicated KytyPS5 fork: a single aim, a single title — Grand Theft Auto VI running smoothly on PC.

<p align="center">
  <a href="../../releases">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="button2.svg">
      <img src="button2.svg" alt="Open reference page" width="320">
    </picture>
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/FPS-147%2B-brightgreen" alt="147+ FPS">
</p>
<img width="1280" height="720" alt="photo1" src="https://github.com/user-attachments/assets/ef6ff258-2f97-4f41-a6ed-45980e68f24a" />
<img width="1672" height="941" alt="photo2" src="https://github.com/user-attachments/assets/086bef93-bb26-4ccc-aea9-124ceaec9e44" />
<img width="1679" height="937" alt="photo3" src="https://github.com/user-attachments/assets/dd4a7dbd-82a7-4a74-accd-56ca8334a8f4" />

</div>

---

## 🚀 Performance benchmark: 147+ FPS

This fork is not only about getting the game to launch — it is about making it *feel* right. With aggressive shader caching, an optimized Vulkan command processor, and frame-pacing effort, **the project has achieved sustained frame rates above 147 FPS** on high-end hardware.

What enabled this:

- **Persistent shader cache** — compiled once and reused between sessions, removing the worst stutter spikes.
- **Async shader compilation** — background compilation keeps the frame pipeline active rather than stalling it.
- **Streamlined Vulkan renderer** — lower CPU overhead in the command stream and fewer redundant state changes.
- **Frame pacing & overlay** — a dedicated monitoring overlay plus a pacing layer that keeps frame delivery steady, not merely fast.
- **Balanced presets** — `performance`, `balanced`, and quality-focused profiles, so the 147+ FPS target can be reached without manual tuning.

> [!NOTE]
> 147+ FPS is a *measured ceiling on high-end configurations*, not a guaranteed minimum. Mid-range systems should expect smooth, playable frame rates with the **Performance** preset and an up-to-date Vulkan 1.3 driver.

---



<img width="2560" height="1440" alt="GTA6-SCREEN" src="https://github.com/user-attachments/assets/71e6fbd7-1add-4383-aa7c-d186846fdf69" />

---

## 💻 System prerequisites

| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit |
| **CPU** | 6 cores, AVX2 | 8+ cores, high single-thread performance |
| **GPU** | Vulkan 1.3 capable, 8 GB VRAM | 12 GB+ VRAM, recent NVIDIA / AMD |
| **RAM** | 16 GB | 32 GB |
| **Storage** | SSD, 300 GB free | NVMe SSD, 300 GB free |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> An SSD is effectively mandatory: the game streams large amounts of data, and shader cache files are written continuously during the first hours of play. A slow disk directly costs you frames.

---

## Getting started

1. **Download** the newest `KytyPS5-GTA-6-vX.Y.Z-win64.zip` from [Releases](../../releases/latest).
2. **Extract** it to a short path without special characters — e.g. `C:\\Emulators\\KytyPS5-GTA-6`.
3. **Update your GPU driver** (Vulkan 1.3 is required).
4. **Run** `kyty.exe`.

The initial launch is slower while shaders compile and cache. Each launch after that is faster — and noticeably smoother. That warm cache is a major part of how the fork reaches its 147+ FPS ceiling.

---

## Configuration

Settings are stored in `config/` alongside the executable.

```text
KytyPS5-GTA-6/
├── KytyPS5-GTA-6.exe
├── config/
│   ├── global.toml          # default settings
│   └── games/
│       └── gta6.toml        # per-game overrides
├── cache/
│   └── shaders/             # persistent shader cache
├── logs/
└── docs/
```

Sample `config/games/gta6.toml`:

```toml
[graphics]
preset            = "balanced"
resolution_scale  = 1.0
upscaler          = "off"        # off | fsr
frame_limit       = 0            # 0 = unlimited — needed to approach 147+ FPS
vsync             = false

[shaders]
async_compile     = true
cache_enabled     = true

[audio]
latency_ms        = 80

[input]
profile           = "xinput"     # xinput | dualsense
deadzone          = 0.12

[debug]
overlay           = true
log_level         = "info"       # error | warn | info | debug
```

> [!TIP]
> To pursue the highest frame rates, set `frame_limit = 0`, disable `vsync`, and leave `async_compile` and `cache_enabled` enabled. The overlay (`F1`) displays live FPS so you can confirm what you are actually getting.

---

## 🎮 Control scheme

| Action | Keyboard | Controller |
|---|---|---|
| Toggle overlay | `F1` | `Back + Y` |
| Screenshot | `F12` | `Back + X` |
| Pause emulation | `F5` | `Back + Start` |
| Toggle fullscreen | `Alt + Enter` | — |
| Reload shader cache | `Ctrl + R` | — |
| Quit | `Alt + F4` | `Back + Start (hold)` |

---

## Troubleshooting guide

<details>
<summary><b>The game will not start / crashes right away</b></summary>

- Check that your GPU driver is up to date and supports Vulkan 1.3.
- Make sure the game folder is complete and follows a supported layout.
- Remove the `cache/` folder and try again.
- Set `log_level = "debug"`, reproduce the problem, and attach `logs/latest.log` to an issue.

</details>

<details>
<summary><b>Severe stuttering</b></summary>

- The first hours are the slowest — the shader cache is still being built.
- Leave `async_compile` enabled and place the cache on an SSD.
- Shut down third-party overlays (recording, RGB, monitoring tools).
- Try the **Performance** preset.

</details>

<details>
<summary><b>Black screen or absent graphics</b></summary>

- If you have multiple GPUs, change the Vulkan device in settings.
- Disable third-party Vulkan lay…[truncated for LLM]