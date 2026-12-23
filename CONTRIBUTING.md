# Contributing Guide

Thank you for your interest in **doro-live2d-pkg**! This repository is a standalone non-commercial fan-art character package for [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio).

## Branch Naming

- `main`: stable released package branch (tracked by `?pkg=Ronronner202/doro-live2d-pkg`)
- `feat/*`: new expressions, props, or deformer features
- `fix/*`: rigging, seam, or layer alignment fixes
- `ui/*`: avatar, preview, or localization tweaks
- `docs/*`: documentation and licensing updates

## Commit Convention (Conventional Commits)

Use `<type>(<scope>): <short description>`:

- `feat`: new feature or expression preset (`MINOR + 1`)
- `fix` / `ui` / `perf`: visual/rig fixes or texture polish (`PATCH + 1`)
- `docs` / `chore`: documentation or maintenance updates

## Semantic Versioning & CDN Cache Hygiene

Every asset, rig, or manifest update MUST bump the version together:

1. Update `"version"` in `characters/doro/rig.json` (this also ensures cache busting on static deployments when PNGs change without layout changes).
2. Add a new version section at the top of `CHANGELOG.md` (`## [X.Y.Z] - YYYY-MM-DD`).
3. Validate `langcore.json`, `characters/doro/pack.json`, `characters/doro/rig.json`, and all `parts/*.png` against LangCore Live2D Studio's `parseRemoteCharacterPack`, `parseRigManifest`, and `audit-layers.mjs`.
4. Commit and create an annotated Git tag: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`.

## Asset & License Rules

- Keep all part filenames strictly ASCII (`[A-Za-z0-9._-]+`), `<= 128` parts, canvas `<= 4096×4096`, and `parts[].src` relative (`parts/<id>.png`).
- Never commit Studio source code, third-party bundled characters, or non-compliant commercial assets into this repository.
- Respect all upstream IP copyrights and the non-commercial fan-art `CC BY-NC-ND 4.0` terms in `LICENSE.md`.
