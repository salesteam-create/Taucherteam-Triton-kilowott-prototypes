# Taucherteam-Triton-kilowott-prototypes

Home page design concept for Taucherteam TRITON. As you scroll, a diver descends from the surface into deep water.

- `index.html`: the full page (styles, script and fonts are inline)
- `frames/`: scroll animation frames (`d*` for desktop, `m*` for mobile)
- `img/`: photos and illustrations

There is no build step. The page loads its frames over HTTP, so run it through a local server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. The enquiry form is a demo and sends nothing.
