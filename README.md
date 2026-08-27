# Speedy Golf Three.js Demo

Standalone one-hole browser golf prototype in a single `index.html` file using Three.js from a CDN.

## Run locally

```bash
python3 -m http.server 8123
open http://127.0.0.1:8123/index.html
```

## Controls

- Aim: left/right arrows or drag
- Swing: 3 clicks — start power, lock power, lock shot shape/spin
- Toggle wind: `W`
- Toggle minimap: `M`
- Reset: `R`

## Features

- One-hole par 4: tee, fairway, green, cup/flag
- Rough, bunker, and water hazards
- Procedural grass/sand textures and animated water
- Club system: Driver, 3-Wood, 7-Iron, Wedge, Putter
- Projectile flight with gravity, drag, wind, and spin influence
- Surface-dependent bounce and roll physics
