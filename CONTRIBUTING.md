# Contributing

Thanks for your interest in contributing to Big Ol' Bass 2 (Recompiled).

## Scope

- Keep game-specific changes in this title repository.
- Framework-level changes belong in the `psxrecomp` / `recomp-ui` submodules
  (pinned commits) and follow their contributing guides.

## Guidelines

- Branch from `main`.
- Do not hand-edit generated code; fix the recompiler and regenerate.
- The recompiled BIOS is the correctness oracle; validate against it.
- Keep changes game-agnostic where possible.
- Test your changes (framework tests under `psxrecomp/tests` and `recomp-ui/tests`).

## Pull Requests

- Describe the change and its motivation.
- Reference related issues.
- Ensure the build and tests pass.

## License

By contributing, you agree that your contributions are licensed under the
project's PolyForm Noncommercial 1.0.0 license (`LICENSE`).