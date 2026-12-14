# Tidepool Jelly · 果冻海屿

A soft little tidepool island living inside a slab of jelly — a single-file Three.js diorama.

![Tidepool Jelly](screenshots/day.png)

## What it is

A cross-section of a tidepool cut out of a warm, translucent slab: water, sand, soil strata, palms, a lighthouse, a wooden pier, and a handful of small creatures. The island itself sits on the back of a sleeping island crab.

- **One file.** `index.html` is the whole project — no build step, no bundler, no image or model assets.
- **Procedural.** Every mesh, texture and material is generated in code. three.js r170 is loaded from a CDN via an import map.
- **Alive.** A height-field water simulation you can drag to make ripples (with foam rings and splash droplets), drifting caustics and underwater light shafts, wind-blown grass and feathered palms, a day/night cycle with moon, stars, fireflies and bioluminescent water, fish that school, and gulls with flapping wings.
- **Jelly wobble.** The whole slab is a soft spring: poke the water, double-click, or wake the crab and it jiggles — the *果冻柔软度* slider controls how long it keeps wobbling.
- **Cinematic finish.** A small post stack adds bloom, gentle tilt-shift depth of field, soft vignette and film grain, with a display-space backdrop that keeps the paper-cream / night-sky gradient exact.
- **Wake the island.** Press *唤醒岛蟹 · wake the island* and the sculpted crab rises with the mountain on its back — eyes, claws and eight jointed legs animate through the whole motion — while the water muddies, debris flies, gulls scatter and the pier breaks apart. Press again to let it sleep and watch the water slowly clear.

## Run

Open `index.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is required for the three.js CDN. Desktop-first; there is a compact mobile layout.

## Controls

| Action | How |
| --- | --- |
| Make ripples | Drag across the water |
| Rotate / zoom | Drag the island / scroll |
| Read a creature | Click it |
| Tide, waves, clarity, jelly softness, day/night | Right-hand panel |
| Poke / double-click | Click water to splash & wobble the slab; double-click to squish every creature |
| Toggle species | Pills in the right-hand panel |
| Pause / reset / random ecosystem | Buttons in the right-hand panel |

## Screenshots

<img src="screenshots/night.png" width="49%"> <img src="screenshots/awake.png" width="49%">

<img src="screenshots/side.png" width="49%"> <img src="screenshots/awakening.png" width="49%">

## Tech

- three.js r170 (ES modules, import map, jsDelivr CDN) with EffectComposer / UnrealBloomPass / OutputPass
- custom CPU water height-field + GLSL surface/wall/caustic/light-shaft shaders, god-ray beams, jelly spring wobble, procedural soil strata, canvas wood/foam/glow textures, instanced grass/kelp/pebbles/debris, day/night lighting, particles
- performance: all lights stay resident (only intensity changes, so no shader recompiles), hidden materials are precompiled behind the loader, the awakened crab is a handful of vertex-coloured merged meshes, shadows refresh every other frame, and an adaptive resolution scaler steps pixel ratio down/up with real frame pacing
- no dependencies to install, no build

## 中文

一池果冻里的潮间带小岛：剖面玻璃方块里装着海水、沙地、土层、棕榈、灯塔、木栈桥和一群会动的小生物，整座岛坐在一只沉睡的岛蟹背上。

直接打开 `index.html` 即可。支持拖水面起涟漪、拖岛屿旋转、滚轮缩放、点生物看卡片；右侧面板可调潮汐、海浪、清澈度、果冻柔软度、昼夜光照，还能一键唤醒岛蟹——它会站起来把山背走、搅浑海水、撞散栈桥。

## Versions / 版本

| 版本 | 内容 | 分支 / 标签 |
| --- | --- | --- |
| **v1214**（2026-12-14，最新） | 视觉与性能大升级：后期管线、水体与材质重写、模型重做、果冻晃动与唤醒动画、卡顿修复 | `main` · `release/1214` · tag `v1214` |
| **v1017**（2026-10-17） | 初始版：单文件场景、水体高度场、岛蟹唤醒与昼夜循环 | `release/1017` · tag `v1017` |

两个版本的说明与源码包见 [GitHub Releases](https://github.com/nano-sun99/island-jelly/releases)；切回旧版：`git checkout v1017` 或 `git checkout release/1017`。

## License

[MIT](LICENSE)
