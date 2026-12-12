# AdamMe — Slides

Slides for **A Stability Analysis of AdamW: Unstable Equilibria and Non-Convergence**
(Baiyu Su, Lizhang Chen, Qiang Liu · The University of Texas at Austin · NeurIPS 2026).
Paper: [arxiv.org/abs/2611.11526](https://arxiv.org/abs/2611.11526)

The deck is a single HTML page (`slides/index.html`).

## KaTeX (required for the math)

Every formula in the slides is written in LaTeX and typeset in the browser by
[KaTeX](https://katex.org) 0.16.11. Without KaTeX the math appears as raw `$...$` source, and without
KaTeX's own fonts the formulas are laid out but drawn in the wrong typeface.

**Nothing to install.** The KaTeX script, its auto-render extension, its stylesheet, and all of its
fonts (as base64 `woff2` data URIs) are embedded directly in `slides/index.html`. So the math renders:

- offline, with no CDN or network access;
- when the file is opened straight from disk (`file://`). Browsers block font files loaded from
  disk by a page with a `null` origin, which is why the fonts are inlined rather than linked;
- from any web server.

KaTeX is MIT-licensed; its license is in `slides/vendor/katex/LICENSE`.
The slide headings and body text use Google Fonts (Charis SIL, Libre Franklin) when online and
fall back to Georgia/Arial offline; this does not affect the math.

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
