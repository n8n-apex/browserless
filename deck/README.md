# APEX Fulfillment Deck

Imported from Claude Design ("10x Output ohne 10x Team", 27 slides, 1920×1080).

Serve the folder over HTTP and open the deck — double-clicking the file does **not** work, because the runtime
loads `deck-stage.js` via `fetch()`, which browsers block on `file://`:

```bash
cd deck && python3 -m http.server 8000
```

Then open http://localhost:8000/APEX%20Fulfillment%20Deck.dc.html.

`APEX Fulfillment Deck.pdf` is a 26-page export (slide 26 "AI-first Playbook" left out) (one image per slide, 3840×2160) for sharing — text in it is not selectable.
Navigate with ←/→, Space, Home/End or number keys.

- `support.js`, `deck-stage.js`, `image-slot.js` — Claude Design runtime (generated, don't edit)
- `vendor/` — React 18.3.1 UMD builds, so the deck runs offline (identical to the unpkg builds; SRI hashes match)
- `assets/`, `fonts/` — only the files the deck references
