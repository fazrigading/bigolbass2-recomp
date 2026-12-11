# Project Structure

```
.
├── CMakeLists.txt          # Big Ol' Bass 2 build entry (PSXTitle)
├── game.toml               # title/disc/recompiler/runtime config
├── title.toml              # title metadata
├── VERSION                 # 0.1.0
├── seeds/                  # Ghidra function seeds (ghidra_funcs.txt)
├── mods/preloaded/         # preloaded mod packages (diagnostics)
├── packaging/              # release packaging (release.toml, START_HERE.txt)
├── psxrecomp/              # framework submodule
├── recomp-ui/              # launcher UI submodule
├── saves/                  # memory card / save data (gitignored)
└── disc/                   # disc image (gitignored, user-supplied)
```
