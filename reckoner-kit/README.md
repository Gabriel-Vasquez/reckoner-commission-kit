# Reckoner thumbnail render kit (V4 Nested Core rev10 — real 3D renders)

**STATUS: DRAFT FOR OWNER REVIEW (2026-12-26).** Six transparent 2048×2048 RGBA cutouts rendered from the
Owner-accepted V4 Nested Core revision 10 rig (`tools/blender/reckoner_split_avatar.py`, same camera, lights,
materials and choreography as the accepted animation clips), with the studio backdrop removed and transparent film.
These replace the earlier programme-matic SVG sketches (rejected as cheap/non-representative).

| File | State | Eye | Use |
|---|---|---|---|
| `01-reckoner-closed-hero.png` | Closed / at rest | Yellow `#FFE45C` | Default brand hero (porthole eye closed shell) |
| `02-reckoner-v1-calm-observing.png` | V1 aperture lift | Yellow `#FFE45C` | Reflection / history / calm observation |
| `03-reckoner-v2-curious-scanning.png` | V2 canopy tilt | Green `#57FF96` | Mystery / exploration / scanning |
| `04-reckoner-v3-calculating.png` | V3 twist reveal | Blue `#4FC3FF` | Mechanism / calculation / systems |
| `05-reckoner-v4-judging-verdict.png` | V4 symmetric breath | Red `#FF5948` | Verdict / consequence / payoff |
| `06-reckoner-v5-alert-tracking.png` | V5 lateral side split | Violet `#C09BFF` | Alert / warning / cosmic scale |

- Manifest: `manifest.json` (state, eye colour, source frame, content box, SHA-256, usage).
- Rules: always include one of these renders as the Reckoner anchor; never AI-redraw/mutate the avatar; transparent
  background; choose state/eye colour for the episode beat; convey movement through the open pose/gyro/orbit geometry,
  never fake speed lines or duplicated avatars.
- Render provenance: Cycles GPU transparent masters 2800×1575, 96 samples, adaptive threshold 0.012, min 48; cutouts
  fitted to 1900 px max content on 2048×2048 RGBA canvas. Master PNGs live under ignored `renders/avatar-vector-kit/final/`.
- Source: `renders/avatar-vector-kit/render_reckoner_kit_stills.py`, `tools/graphics/build_reckoner_render_kit.py`.
