# Face-Off Games hub — project context

Read with `/root/.claude/CLAUDE.md`, which sets the rules and wins over this file: push to GitHub after each verified change,
AAA contrast on painted pixels, the royal palette, the program footer, Easier reading everywhere.

## What this is

`index.html` is the whole site: a landing page for the five Face-off games, one tile of links on the program's royal blue gradient, opened
from the Cyber Warrior Command Center. Easier reading is the program's `cwp-easier-reading.js`. GitHub Pages serves `main`.

## The accreditation pass (14 December 2026)

The owner, 14 December 2026: "Yes, start on the quick wins" (the tiles, the Face-off games, Port Quiz, the Retake Planner).
Its hover and focus rule and its gradient already carried the corrections below; this pass added the footer.
- **The program footer** in place of the short one, which was faded to 80% (5.97-6.54:1 on the gradient).
- **The CySA+ tile's own corrections**, approved there, on every tile page: the gradient's light end deeper (`#1b3068`; white
  on `#2f4fb0` is 6.85:1), the link plates' white wash thinner (0.06; at 0.08 white link text fell to 6.9:1 on the
  gradient's brightest band), and hover and keyboard focus darkening the link with an outline instead of a white wash (which
  left the link's own text at 5.0-5.3:1 at the moment someone reads it).

## Checks: `verify/` (need Playwright and Chromium; not needed to run the site)

`bash verify/all.sh` runs the program's tools (see CySA-Sims' and Network-Sims' CLAUDE.md for how each works and was
calibrated) and `aaa-focus.mjs`: every link and button reached by Tab and then hovered, each state measured on painted pixels
(the original Core 1 tile fails it on all three links, 5.05-5.30:1).
