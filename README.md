<p align="center"><img src="screenshots/icon.png" width="220" alt="TFG1 Devastation icon"></p>

# TFG1 Devastation: a devlog

> **No APK release.** This is a personal project. No APK, game files, code or download links are shared here. Please don’t ask. 🙏

Transformers: Devastation (PC, 2015) statically recompiled to run natively on an Android phone. Built from a phone, mostly with GitHub Actions, by **trEEgEcko & Claude**.

![Title](screenshots/1-title.jpg)

## Tested on
Moto G Stylus 2023 (Snapdragon 6 Gen 1, Adreno 710) only. At 67% render scale: about 40–50 fps in light scenes, about 20–35 fps in fights.

## Journey (about a month, up to Christmas 2026)
| When | Milestone |
|---|---|
| Late Nov – early Dec | Studying the game, recompiling the x86 code, many failed builds |
| Mid Dec | The game runs on Android, then controller, saves and widescreen |
| Dec 21–22 | Sound and boot movies |
| Dec 22 | Speed and audio stutter fixes |
| Dec 22–23 | New touch controls, Options card, save export/import, cheats |
| Dec 24 | Custom Turnip driver import and one-tap restart |

## What we learned
- **Measure first.** One texture read-back was eating most of the frame time in heavy scenes. Making it non-blocking freed it.
- **Profile the CPU.** `simpleperf` showed address lookup for indirect calls near 14%. A small cache fixed most of it.
- **Audio stutter was scheduling.** The mixer thread needed priority. Silence in fights went from about 70% to about 1%.
- **Phone CPU is the limit** in big fights. Lowering graphics helps light scenes far more.

## If you want to try your own
Use only a game you legally own. Rough order of work, expect **several weeks**:

1. Study the executable: size, imports, graphics and audio APIs.
2. Static recompilation: x86 to C, then compile for arm64.
3. A runtime that stands in for Windows: files, threads, memory, timing.
4. Graphics: Direct3D 9 to Vulkan (for example DXVK Native).
5. Audio, video and controller input.
6. Performance: logs, profiler, then fix the biggest cost first.
7. The app itself: touch controls, options, saves.

## Still to do
- A small stutter on some logo movies
- Testing on other GPUs

## Screenshots
![Options](screenshots/2-options.jpg)
![Cheats](screenshots/3-cheats.jpg)
![Driver and saves](screenshots/4-driver-saves.jpg)
![Main menu](screenshots/5-main-menu.jpg)
![The Ark](screenshots/6-ark.jpg)
![Optimus Prime](screenshots/7-prime.jpg)
![Gameplay](screenshots/8-gameplay.jpg)

---
*Fan project, not affiliated with or endorsed by Hasbro, Activision or PlatinumGames. All game content belongs to its owners.*

**Merry Christmas! 🎄**

<p align="center"><img src="screenshots/gecko.png" width="160" alt="gecko"><br>trEEgEcko &amp; Claude</p>
