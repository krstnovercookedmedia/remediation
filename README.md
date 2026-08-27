# Accessible PDF Remediation — Overcooked Media

A single static landing page for Overcooked Media's PDF remediation service.
No build step, no dependencies — `index.html` + `styles.css`.

## Brand tokens

Sampled from the live site and defined once at the top of `styles.css`:

| Token      | Value     | Use                          |
| ---------- | --------- | ---------------------------- |
| `--black`  | `#0A0A0A` | Page background              |
| `--white`  | `#FCFCFE` | Primary text on black        |
| `--orange` | `#FF4924` | Accent, CTAs, orange bands   |
| `--grey`   | `#CACACA` | Secondary text on black      |
| `--dim`    | `#8A8A8A` | Small print on black         |

Type is **Inter Tight** (400/500/600/700/900) from Google Fonts, as the closest
freely-available match to the site's grotesque. Swap the `--sans` token and the
`<link>` in `index.html` if the real brand face is licensed for web use.

### One hard constraint

White on `#FF4924` is only **3.29:1** — below the 4.5:1 WCAG AA floor for body
text. Orange surfaces therefore take **black text only**. The `.band-orange`
block redefines `--fg`, `--muted`, `--line` and `--focus` for that context, so
anything placed inside it inherits safe colours automatically.

Verified ratios on `#0A0A0A`: white 19.32:1 · grey 12.08:1 · orange 5.87:1 ·
dim 5.73:1. Black on orange: 5.87:1.

## Accessibility

The page is built to the standard it sells. Verified with axe-core
(WCAG 2.0/2.1/2.2 A + AA + best-practice):

- **0 violations**, 31 passes.
- All 12 focusable stops have a visible focus indicator.
- No horizontal overflow at 320/390/768/1024/1440px, or at 200% zoom.
- In-page anchors clear the sticky header via `scroll-margin-top`.
- Scroll reveals are opt-in through JS and disabled under
  `prefers-reduced-motion`; with JS off, all content renders from first paint.

The 10 axe "incomplete" items are text over the hero's gradient bloom, which
axe cannot resolve automatically. Checked by hand against the bloom's
worst-case composite (`#34150E`): white 16.27:1, grey 10.17:1, orange headline
4.95:1 — all pass.

## Local preview

```sh
python3 -m http.server 8099
# → http://localhost:8099
```

## Deploying

Static — no framework, no build command, output directory is the repo root.
