# Technology Stack

- **Languages:** C (runtime, C99), C++ (recompiler, C++20), Python (build/release tools)
- **Build:** CMake 3.20+, Ninja, MSVC/MinGW/Clang/GCC
- **Runtime:** SDL3 (SDL2 fallback), OpenGL (default), experimental Vulkan, software renderer
- **Framework:** PSXRecomp (submodule) + recomp-ui (submodule)
- **Mod format:** `.psxmod` (guarded patches/overlays)