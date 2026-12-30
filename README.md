# Taucherteam-Triton-kilowott-prototypes

Home page design concept for Taucherteam TRITON. As you scroll, a diver descends from the surface into deep water.

- `index.html`: the full page (styles, script and fonts are inline)
- `frames/`: scroll animation frames (`d*` for desktop, `m*` for mobile)
- `img/`: photos and illustrations (`c-*`, `s-*` and `j-*` are stock photos, `logos/` are client logos)

There is no build step. The page loads its frames over HTTP, so run it through a local server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. The enquiry form is a demo and sends nothing.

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
