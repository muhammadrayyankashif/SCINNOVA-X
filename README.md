# SCINNOVA X — Official Website

Official website for **SCINNOVA X** (Cedar College's 10th flagship STEM Olympiad, **8–10 January 2027**).

**Live site:** [scinnova.cedar.edu.pk](https://scinnova.cedar.edu.pk) · **GitHub Pages mirror:** [muhammadrayyankashif.github.io/SCINNOVA-X](https://muhammadrayyankashif.github.io/SCINNOVA-X/)

## My Role

Sole designer and developer (Head of Innovation & Development, **Cedar CREW**, Robotics Society at Cedar College). I also built the previous edition, [SCINNOVA IX](https://github.com/muhammadrayyankashif/SCINNOVA-IX).

## Pages & Structure

- `index.html` — Landing page, event dates & overview
- `about.html` — Event background & mission
- `modules.html` — Competition modules (Asclepius, Freud, Ptolemy's, Qwerty, Redshift, Arcanum, Automaton, Illuminatio, Planck's Paradox)
- `core-team.html` & `team.html` — Organizing committee & team
- `faqs.html` — Participant FAQs
- `404.html` — Fallback error page

```text
css/        # Entry stylesheet, refinements, and bundled/minified output
js/         # Source script, vendor libraries, and minified bundle
public/     # Logos, module artwork, ambassador assets, and audio
scripts/    # Domain configuration utility (set-domain.mjs)
```

## Build & Verify

No runtime dependencies; uses `esbuild` (`^0.25.0`) as a dev dependency to bundle and minify assets.

```bash
npm install
npm run build       # Runs build:css and build:js
npm run verify      # Syntax-checks js/main.js, js/main.min.js, and scripts/set-domain.mjs
```

To update the configured domain before deploying to a new host:

```bash
npm run set-domain
```
