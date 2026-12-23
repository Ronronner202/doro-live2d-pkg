# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-23

### Added
- Added zero-code declarative plugin `plugins/doro-motions/plugin.json` registered in `langcore.json` (loads automatically with `?pkg=Ronronner202/doro-live2d-pkg`, no sandbox permission prompt required).
- **10 signature Doro motion clips** with 5-language labels (`zh-CN`, `zh-TW`, `en`, `ja`, `ko`):
  - Loopable motions: `doro_happy_dance` (Doro Happy Dance), `doro_excited_hop` (Excited Hop Cheer), `doro_shy_fidget` (Shy Fidget), `doro_sleepy_doze` (Sleepy Doze), `doro_3d_showcase` (3D 9-Axis Orbit).
  - One-shot interactive motions: `doro_wave_hi` (Wave Hello), `doro_peek_stare` (Peek & Stare), `doro_nod_agree` (Enthusiastic Nod), `doro_shake_no` (Dramatic Head Shake), `doro_pout_tantrum` (Pouty Tantrum).
- **3 pastel Doro stage themes**: `doro_sakura_cream` (Sakura Cream), `doro_lavender_dream` (Lavender Dream), and `doro_tangerine_glow` (Tangerine Glow).
- Bumped `characters/doro/rig.json` version to `1.1.0`.

## [1.0.0] - 2026-12-23

### Added
- Initial public release of the standalone **Doro** decentralized GitHub character package (`?pkg=Ronronner202/doro-live2d-pkg`) for LangCore Live2D Studio (`langcore.json` schema v1, `rig.json` schema v2).
- 47 native RGBA layered parts (`1200×1600` logical canvas) featuring plump 3D vinyl rendering, C2-continuous marshmallow torso/neck dome, front-fused seamless feathered arms, and zero-gap rear hair.
- True 3D spherical 9-axis head-turn deformers (`head9Axis` with `extended` interpolation, 9 deformer groups including 3D-locked `neck_shadow`) and live directional lighting/shadows (`light`, `bangsShadow`, `backHairShadow`, warm-mauve `neckShadow`, `collarTop: 0.41`, `torsoTurn`, `eyeJelly`).
- 10 custom Doro expressions (`crying`, `blep`, `love`, `sparkle`, `angry`, `sweat`, `dizzy`, `blank`, `gloom`, `cool`) in addition to the 8 built-in Studio presets (18 expressions total) plus 5-language `i18n` copy (`zh-CN`, `zh-TW`, `en`, `ja`, `ko`).
- Non-commercial fan-art attribution and `CC BY-NC-ND 4.0` package licensing (`LICENSE.md` and `characters/doro/LICENSE.md`).
