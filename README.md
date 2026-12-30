# Taucherteam-Triton-kilowott-prototypes

Home page design concept for Taucherteam TRITON. As you scroll, a diver descends from the surface into deep water.

- `index.html`: the full page (styles, script and fonts are inline)
- `frames/`: scroll animation frames (`d*` for desktop, `m*` for mobile)
- `img/`: photos and illustrations (`c-*` are stock photos, `logos/` are client logos)

There is no build step. The page loads its frames over HTTP, so run it through a local server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. The enquiry form is a demo and sends nothing.

## Photo and font credits

Stock photos from Unsplash, under the [Unsplash License](https://unsplash.com/license). They set the scene and do not show TRITON's own jobs.

| File | Photographer | Source |
|---|---|---|
| `barge.webp`, `river.webp` | Bernd Dittrich | https://unsplash.com/photos/I_GmyLbuyCc |
| `c-diver*.webp` | Oskar Kadaksoo | https://unsplash.com/photos/W4z6r3JhYns |
| `c-gear.webp` | J.f Manzanero | https://unsplash.com/photos/QovxyL_FLTs |
| `c-tanks*.webp` | Ivan Bandura | https://unsplash.com/photos/Ac97OqAWDvg |
| `c-harbour*.webp` | Konstantin Artyushkevich | https://unsplash.com/photos/cCPhqjPUhOo |
| `c-lock.webp` | Wolfgang Weiser | https://unsplash.com/photos/jj0ZG04tfZ8 |
| `c-surface.webp` | Digital Reach | https://unsplash.com/photos/ZwcCisqoAv4 |
| `c-bubbles.webp` | Valentin | https://unsplash.com/photos/KXCsV05zJA8 |

Fonts: Jura and Google Sans Flex, both SIL Open Font License.

Client logos belong to their owners and come from each company's own website. LWL is shown as plain text for now. Confirm the client list and permission to show the logos with TRITON before going live.
