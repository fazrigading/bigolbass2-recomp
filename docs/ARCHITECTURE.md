# Architecture

This repository is a *title project*: game-specific data (`game.toml`, `title.toml`,
seeds, mods) at the root, with `psxrecomp/` and `recomp-ui/` as root-level
submodules providing the shared engine and launcher UI.

The recompiler translates the PS1 MIPS executable into C, linked against the PS1
hardware runtime. Overlays streamed from disc are captured and compiled to native
code; a small interpreter acts as the correctness fallback.

See also:
- `psxrecomp/docs/ARCHITECTURE.md`
- `psxrecomp/docs/EXECUTION_MODEL.md`