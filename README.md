# AdamMe — Slides

Slides for **A Stability Analysis of AdamW: Unstable Equilibria and Non-Convergence**
(Baiyu Su, Lizhang Chen, Qiang Liu · The University of Texas at Austin · NeurIPS 2026).
Paper: [arxiv.org/abs/2611.11526](https://arxiv.org/abs/2611.11526)

The deck is a single HTML page (`slides/index.html`). Math is rendered with a bundled copy of
[KaTeX](https://katex.org) (MIT license, in `slides/vendor/katex/`), so it works offline.

## Display the slides

Clone the repository:

```bash
git clone https://github.com/Baiyu-Su/AdamMe.git
cd AdamMe
```

Then either open the page directly in your browser:

```bash
open slides/index.html        # macOS
xdg-open slides/index.html    # Linux
start slides\index.html       # Windows
```

or serve it locally and visit <http://localhost:8000>:

```bash
python3 -m http.server 8000 --directory slides
```

## Controls

| Key | Action |
|---|---|
| `→` / `Space` / `PageDown` | next slide |
| `←` / `PageUp` | previous slide |
| `Home` / `End` | first / last slide |
| `f` | toggle full screen |

Append `#N` to the URL to jump to slide `N` (e.g. `index.html#5`).
Slide 2 (AdamW trajectory and 3-D phase portrait) and slide 5 (eigenvalue sweep) animate automatically.
To export a PDF, use the browser's **Print → Save as PDF** (one slide per page).
