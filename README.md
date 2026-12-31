# Taucherteam-Triton-kilowott-prototypes

Home page design concept for Taucherteam TRITON. As you scroll, a diver descends from the surface into deep water.

- `index.html`: the full page (styles, script and fonts are inline)
- `frames/`: scroll animation frames (`d*` for desktop, `m*` for mobile)
- `img/`: photos and illustrations (`c-*`, `s-*` and `j-*` are stock photos, `logos/` are client logos)

- `3d/`: second version of the page with a live 3D diver, see [3D version](#3d-version)

There is no build step. The page loads its frames over HTTP, so run it through a local server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000, or http://localhost:8000/3d/ for the 3D version. The enquiry form is a demo and sends nothing.

## 3D version

The page in `3d/` replaces the animation frames with a real-time 3D scene. The diver is tied to the scroll and passes three places on the way down: a bridge pier (inspection), a harbour wall (welding) and the deep bed with a wreck (special jobs). The folder works on its own and does not use any file outside it.

- `3d/index.html`: the full page (styles, script and fonts are inline)
- `3d/dive3d.js`: the 3D scene: water, light, diver, places and picture quality control
- `3d/diver.json`: the diver's suit and skeleton, made for this project
- `3d/scan.json`, `3d/t/`: scanned objects and surface textures (`t/s/` is the smaller set for phones)
- `3d/three.min.js`: three.js r160
- `3d/first.webp`: still picture of the opening, shown while the scene loads and where 3D is not available

The scene lowers its own sharpness on slower computers so that scrolling stays smooth. Visitors who prefer reduced motion get still scenes.

| File | Name | Source | License |
|---|---|---|---|
| `t/conc_*` | Cracked Concrete Wall | [Poly Haven](https://polyhaven.com/a/cracked_concrete_wall) | CC0 |
| `t/raw_*` | Concrete Debris | [Poly Haven](https://polyhaven.com/a/concrete_debris) | CC0 |
| `t/rust_*` | Rusty Metal 04 | [Poly Haven](https://polyhaven.com/a/rusty_metal_04) | CC0 |
| `t/iron_*` | Rust Coarse 01 | [Poly Haven](https://polyhaven.com/a/rust_coarse_01) | CC0 |
| `t/sand_*` | Coast Sand 01 | [Poly Haven](https://polyhaven.com/a/coast_sand_01) | CC0 |
| `t/rock_*` | Rock Boulder Dry | [Poly Haven](https://polyhaven.com/a/rock_boulder_dry) | CC0 |
| `t/weed_*` | Coral Mud 01 | [Poly Haven](https://polyhaven.com/a/coral_mud_01) | CC0 |
| `t/ship.webp`, `scan.json` | Stern Of SS Rifle | Scottish Maritime Museum, Sketchfab | CC0 |
| `t/barA.webp`, `scan.json` | Crustaceans: Balanus sp. (PRI 71767) | Digital Atlas of Ancient Life, Sketchfab | CC0 |
| `t/barB.webp`, `scan.json` | Barnacles: Balanus concavus (PRI 78785) | Digital Atlas of Ancient Life, Sketchfab | CC0 |
| `three.min.js` | three.js | https://threejs.org | MIT |

## Photo and font credits

Stock photos from Unsplash, under the [Unsplash License](https://unsplash.com/license). They set the scene and do not show TRITON's own jobs.

| File | Photographer | Source |
|---|---|---|
| `c-diver*.webp` | Oskar Kadaksoo | https://unsplash.com/photos/W4z6r3JhYns |
| `c-tanks*.webp` | Ivan Bandura | https://unsplash.com/photos/Ac97OqAWDvg |
| `c-harbour*.webp` | Konstantin Artyushkevich | https://unsplash.com/photos/cCPhqjPUhOo |
| `c-surface.webp` | Digital Reach | https://unsplash.com/photos/ZwcCisqoAv4 |
| `c-bubbles.webp` | Valentin | https://unsplash.com/photos/KXCsV05zJA8 |
| `s-pier.webp` | Paul Kapischka | https://unsplash.com/photos/kC5kGRlgZ5w |
| `s-pipe.webp` | Hotaka Saito | https://unsplash.com/photos/vUKiB4bDApM |
| `s-sheet.webp` | Wolfgang Weiser | https://unsplash.com/photos/QEch1ZRJDOY |
| `s-hull.webp` | ün LIU | https://unsplash.com/photos/StjJnx3dGTg |
| `s-quay.webp` | Wolfgang Weiser | https://unsplash.com/photos/R2Ay5r6katw |
| `s-lock.webp` | bruno orue | https://unsplash.com/photos/GzR4vIFxunY |
| `s-scour.webp` | Sheng Hu | https://unsplash.com/photos/5hfROzsuPgQ |
| `s-weld.webp` | Shavr IK | https://unsplash.com/photos/9qJxv4SMwp0 |
| `s-tank.webp` | Luo Jin Hong | https://unsplash.com/photos/clLHgqSV3Pw |
| `s-uxo.webp` | Leo Talabardon | https://unsplash.com/photos/iRuMoVQtjRs |
| `s-water.webp` | Matt Benson | https://unsplash.com/photos/gGAtYcU6618 |
| `s-hydro.webp` | Nishal Pavithran | https://unsplash.com/photos/-7mHOd3QJpM |
| `j-crane.webp` | Michael Kora | https://unsplash.com/photos/6VccQiZtVFc |
| `j-boats.webp` | Dave Meckler | https://unsplash.com/photos/4dJRKCUVdoQ |
| `j-lock.webp` | Wolfgang Weiser | https://unsplash.com/photos/j8fZDWqUYmA |

The liquid pointer effect on the hero and the dive is a plain WebGL version of RippleDistortion from [React Bits](https://reactbits.dev).

Fonts: Jura and Google Sans Flex, both SIL Open Font License.

Client logos belong to their owners and come from each company's own website. LWL is shown as plain text for now. Confirm the client list and permission to show the logos with TRITON before going live.

## Languages

The DE/EN switch in the menu translates the page in place and keeps the reader at the same spot. Add `?lang=de` to the address to open it in German. All German texts are in the `DE` list in the script. They need a check by a native speaker at Triton before launch.
