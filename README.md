# 🎣 Big Ol' Bass 2 (Recompiled)

![Version](https://img.shields.io/badge/version-0.1.0-blue)
![License](https://img.shields.io/badge/license-PolyForm%20Noncommercial-orange)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey)
![Status](https://img.shields.io/badge/status-beta-yellow)
[![Download](https://img.shields.io/badge/download-latest_release-brightgreen)](releases)

A native PC recompilation of the PlayStation 1 title **Big Ol' Bass 2** 
(SLUS-01259), built with the PSXRecomp framework. Play the game you own on 
Windows/Linux with higher resolution, widescreen, mods, and more. 
No game disc or retail BIOS is included -- you supply your own.

## 📖 Background

This game holds many memories for me in my childhood -- beside _Crash Team Racing_, 
even though it is not the best fishing game according to most gamers, but it has 
colored my heart into gaming and programming ever since. I love to go fishing 
with my late father, and I was afraid to touch fishes with sharp fins, but I 
really curious of what else that lurks in the river. 

This **Big ol' Bass 2** game cures that curiosity without endanger my younger 
self. I still love the euphoria of catching huge, enormous, unique, monster-size 
fishes and _not fishes_, collecting them into digital aquarium. I played it few 
times on ePSXe and Duckstation, with my older brother too.
I forever thank my father for giving happiness and joyful childhood with 
Sony Playstation. Rest in heaven, dad.

I saw a lot of game recompilation projects and never saw **Big Ol' Bass 2** 
anywhere, either in GitHub or results from search engines. So, I decided to recomp 
it myself using PSXRecomp framework. I hope you enjoy this game recompilation.

## 🚧 Project Status

Beta. The game runs as majority-native code on Windows and Linux; overlay
coverage grows as areas are visited. Internal resolution, widescreen, mods, and
netplay are supported. Save compatibility and accuracy are ongoing.

## ⬇️ Download & Play

1. Grab the latest release for your platform from the [Releases](releases) page.
2. Extract the archive and run `BigOlBass2` (Windows) or the Linux build.
3. When prompted, select your legally owned Big Ol' Bass 2 disc image.
4. OpenBIOS is bundled, so no BIOS dump is required. Optionally pick a retail
   `SCPH1001.BIN` in settings.

## 🖼️ Screenshots

Screenshots coming soon. 
<!-- Add captures to `docs/screenshots/` and reference them here. -->

## ✅ Prerequisites

- A legally obtained Big Ol' Bass 2 disc image (`.cue` + `.bin`, `.iso`, or `.chd`)
- Windows 10+ or a modern Linux distribution (Ubuntu, Debian, Fedora, Arch, etc.)
- A GPU supporting OpenGL (Vulkan experimental, software fallback available)
- Optional: a legally obtained retail PS1 BIOS dump (`SCPH1001.BIN`)

## 📋 Requirements

- Internal resolution starts at 4x on a fresh profile; 1x–32x choices are subject
  to your GPU's texture and memory limits.
- Existing saved choices are preserved across updates.
- Keep your native memory cards and settings when updating.

<!--
## ⚙️ Setup

- Launch the executable and choose your disc when prompted.
- Use the launcher to configure controls, video, and mods.
- Memory cards are stored in the `saves/` folder next to the executable.

## 🎮 Controls

- Keyboard and Xbox-style controllers work out of the box.
- Fullscreen toggle: F11 / Alt+Enter / Cmd+F.
- Detailed button maps and rebinding live in the launcher and in-game menu.

## 🧩 Mods

A preloaded Diagnostics mod is included (Input Recording + Input Display). More
mods can be installed through the launcher's Mods manager as `.psxmod` packages.
-->

## ⚖️ Legal

This project does not include or distribute any copyrighted game disc images,
retail PS1 BIOS images, or game assets. Users must supply their own legally
obtained copies. 

The bundled OpenBIOS (MIT-licensed, from PCSX-Redux) is
distributed under its own notice at `psxrecomp/bios/OpenBIOS.LICENSE`. 

Release executables contain statically recompiled (machine-translated) builds of the
original game code.

## 🙏 Acknowledgements

- [PSXRecomp](https://github.com/RetroPortingToolKit/psxrecomp) — static
  recompilation framework for the PlayStation 1.
- [recomp-ui](https://github.com/RetroPortingToolKit/recomp-ui) — shared
  launcher and in-game settings UI.
- [OpenBIOS](https://github.com/grumpycoders/pcsx-redux) — open-source
  PlayStation BIOS (MIT).
- RetroPortingToolkit collective.

## 📜 License

PolyForm Noncommercial 1.0.0 — see `LICENSE`.
Copyright (c) 2026 Fazri Gading.

## 👨‍💻 For Developers

Technical details (architecture, tech stack, project structure, build/release,
coding standards, testing, contributing) live in [`docs/`](docs/).
See also [`CONTRIBUTING.md`](CONTRIBUTING.md).
