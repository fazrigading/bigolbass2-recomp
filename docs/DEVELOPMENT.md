# Development

## Build

```sh
git clone --recurse-submodules <this-repo> && cd bigolbass2-recomp
python psxrecomp/tools/title.py build --project-root . --mode release \
  --disc <original-disc> --bios <original-SCPH1001-image>
```

## Release

```sh
python psxrecomp/tools/package_title_release.py --root . --channel public \
  --bios <original-SCPH1001-image>
```

## Workflow

- Branch from `main`; keep game-specific work in this repo, framework changes in
  `psxrecomp`/`recomp-ui` submodules pinned to specific commits
- Build with the commands above; generated code lives under `build/generated/game`

## Coding Standards

Follow the framework conventions in `psxrecomp/CONTRIBUTING.md` and 
`psxrecomp/CLAUDE.md`: generated code is never hand-edited (fix the recompiler 
and regenerate), and the recompiled BIOS is the correctness oracle.

## Testing

- Framework tests live under `psxrecomp/tests` and `recomp-ui/tests`
- Run CTest in those submodules; title-level validation uses the framework's
  conformance/playtest tooling

## Contributing

Contributions welcome. Keep changes game-agnostic where possible; game-specific
logic stays in this title repo. See `psxrecomp/CONTRIBUTING.md` and
`psxrecomp/docs/GAME_PROJECT_SETUP.md`.
