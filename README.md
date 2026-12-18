# Delta — Live2D Character Package

Zero-SDK WebGL2 Live2D character package for **Delta**, built for [LangCore Live2D Studio](https://github.com/Misakago/langcore-live2d-studio) (`schema: 2`, 42 native RGBA parts).

## Live Demo

- **Launch in LangCore Live2D Studio (`main`)**:
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Taemin0411/delta-live2d
- **Pinned Immutable Release (`@v1.0.0`)**:
  https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=Taemin0411/delta-live2d@v1.0.0
- **GitHub Pages Entry**:
  https://taemin0411.github.io/delta-live2d/

## Character Highlights

- **42 Native RGBA Parts** (`864×1152` logical canvas, high-resolution native facial & eye micro-layers, `eyeY / H = 0.251` calibrated for mobile headroom)
- **Complete Occlusion Painting**: Solid nape-matched dark shadow interior behind the face (`0` missing pixels verified by `check_rear_hair.py`), extended neck under the jaw, rounded shoulder caps behind the oversized zip jacket, and extended skirt waistband
- **Full Facial & Expression Rig**: Independent sclera/iris/dual highlights/starry overlays, curved closed eyes, full AIUEO mouth kit (`mouth_cavity`, `mouth_teeth`, `mouth_tongue`, `mouth_lip_open`, `mouth_pout`, `mouth_closed`), translucent brows & lashes over bangs
- **Layered Physics**: Long blue-underlit wavy rear hair, framing side locks, bouncy ahoge, pleated skirt with garter straps, independent shoulder-pivoted sleeves, split neck headphones (`collar_headphones_back` + `collar_headphones`), and hollow triangle hairpin

## Package Layout

```text
langcore.json
characters/delta/
  pack.json
  rig.json
  avatar.png
  LICENSE.md
  parts/*.png   (42 native RGBA parts)
```

## License & Credits

- **Character Artwork & Rig**: Copyright © Taemin0411. See [`characters/delta/LICENSE.md`](./characters/delta/LICENSE.md).
- **Studio Runtime**: [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) (GNU AGPL-3.0-only).
