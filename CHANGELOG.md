# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.0] - 2026-12-24

### Added
- **Pixel-Locked 3D Matte-Walnut Figure Stand (`prop_figure_stand` · `🪵 胡桃木底座`, default ON, toggleable)** — bringing Doro to **53 native RGBA layers**:
  - Rendered at `zIndex: 0` right beneath Doro's soles with fine biscuit-walnut grain, chamfered upper bevel highlight, realistic dual-sole contact occlusion shadows, and soft ambient drop shadow.
  - Because the stand lives inside Doro's own rig, her feet stay 0px locked to the stand with zero floating across every viewport aspect ratio, zoom level, and pan offset, while remaining one-click toggleable in the `props` panel.
- **Primary Photorealistic Resident Stage Wallpaper (`doro_sunlit_desk` · `🍊 阳光木桌桌搭（常驻壁纸）`)**:
  - Added a horizon-aligned (`y = 60.3%`) 16:9 photorealistic sunlit pale-oak windowsill desk backdrop (`plugins/doro-motions/themes/doro-sunlit-desk.webp`) with shallow-DOF cream linen curtains, a matte ceramic bowl of fresh tangerines (`欧润吉`), and pastel pink roses in a frosted vase — paired seamlessly with Doro's pixel-locked walnut stand.
  - Kept `doro_sunlit_bokeh` (`✨ 橘影粉霞光斑`) as theme #2 (5 stage themes total) and bumped `characters/doro/rig.json` version to `1.5.0`.

## [1.4.0] - 2026-12-24

### Added
- **Horizon-Free 16:9 Optical Bokeh Resident Stage Wallpaper (`doro_sunlit_bokeh` · `🍊 橘影粉霞光斑（常驻壁纸）`)**:
  - Added an 85mm f/1.2 photorealistic shallow-DOF optical bokeh backdrop (`plugins/doro-motions/themes/doro-sunlit-bokeh.webp`) with zero floor/table horizon line (eliminating floating artifacts at any zoom, pan, or jump pose) and matching Doro's upper-left diffused daylight, framed softly by sunlit ripe tangerines (`欧润吉`) on the left and pastel blush-pink roses on the right.
  - Registered as the #1 featured theme in `plugins/doro-motions/plugin.json` (4 stage themes total) and added direct `?stageTheme=...` links in `README.md` so opening the share URL automatically loads the resident wallpaper.
- **New Universal Loop Motion (`doro_idle_blink` · `✨ 软萌待机眨眼` / Cozy Idle & Blink)**:
  - Added a seamless 7.6s looping idle animation in `plugins/doro-motions/plugin.json` (15 motions total) combining soft marshmallow head/body sway, gentle curious eye glances, and natural single & double blinks without overriding mouth/brow/blush parameters so it stacks cleanly over any expression (Default, Big Grin, Crying, Blep, etc.).

## [1.3.0] - 2026-12-24

### Added
- **New custom expression `grin` (`大呲牙` / Big Grin)** — bringing Doro to **19 expressions** and **52 native RGBA layers**:
  - `mouth_grin_teeth` (`role: "mouth_closed"`): cute compact Nendoroid tampo-print rounded 4-tooth grin synced to `doro_mouth_3d` (upgraded to `6×6` 3D lattice) with automatic fade-out on AIUEO vowels and live speech lip-sync (zero mouth overlap).
  - `brow_R_grin` & `brow_L_grin` (`role: "brow"`, `side: "R"/"L"`): silky curved joyful brow arches tracked by `doro_eyes_3d` and live brow parameters.
  - `expr_grin_blush` (`role: "face_extra"`): smooth airbrushed warm peachy-coral cheek blush tracked by `doro_face_3d`.
- Bumped `characters/doro/rig.json` version to `1.3.0` and updated 5-language `pack.json` copy and package metadata.

## [1.2.1] - 2026-12-24

### Changed
- Removed both hand-held orange bag props (`prop_orange_bag_R` and `prop_orange_bag_L`) based on visual feedback so Doro's marshmallow arms move completely freely and naturally during all motions.
- Retained the toggleable `prop_head_orange` (`🍊 头顶小橘子`, 3D 9-axis head-tracked) prop, full AIUEO mouth compatibility fix, all 18 expressions, 14 declarative motions, and 3 pastel stage themes (48 layers total).

## [1.2.0] - 2026-12-23

### Added
- **3 toggleable 3D vinyl orange props** (`visible: false` by default, declared in `characters/doro/pack.json` `props[]` with 5-language labels):
  - `prop_orange_bag_R` (`右手橘子袋`) & `prop_orange_bag_L` (`左手橘子袋`): clear frosted plastic bags filled with plump matte-vinyl 3D oranges tucked naturally beneath Doro's paws, driven by native **`grip` (`mode: "pendulum"`)** physics locked to `arm_R` / `arm_L` paw tips.
  - `prop_head_orange` (`头顶小橘子`): glossy 3D tangerine with twin organic leaves perched on Doro's pink crown, tracked by a dedicated 10th 3D spherical deformer (`doro_head_orange_3d`).
- **4 additional signature Doro motions** (14 motions total in `plugins/doro-motions/plugin.json`):
  - `doro_spin_wiggle` (✨ 开心摇摆转圈 / Happy Wiggle Spin)
  - `doro_blep_tease` (😛 卖萌吐舌摇 / Playful Blep Tease)
  - `doro_cry_sob` (🥺 委屈抽泣晃 / Sobbing Wiggle)
  - `doro_orange_cheer` (🍊 橘子丰收舞 / Orange Harvest Cheer)

### Fixed
- **Full AIUEO & speech lip-sync mouth compatibility across all 18 expressions**: reassigned `mouth_wavy_sad` from `role: "face_extra"` to `role: "mouth_closed"` so `委屈哭哭` (`crying`) and `阴沉黑化` (`gloom`) automatically fade out the wavy closed mouth whenever `A / I / U / E / O` vowels or live speech open the mouth (zero overlap/collision).
- Upgraded `mouth_teeth.png` proportions inside `mouth_cavity` so the `I` (`い`) and `E` (`え`) vowel shapes read clearly with distinct upper anime teeth.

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
