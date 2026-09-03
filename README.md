# Face Off Games

A standalone landing page for the **Face Off** live review tournaments — part
of the **Cyber Warrior Program**. Royal Blue background matching the
[Cyber Warrior Command Center](https://rafikiscyent888.github.io/Cyber-Warrior-Command-Center-2.0/),
with a single Royal Green "Face Off Games" tile linking out to one game per
exam track:

- [Face Off: A+ Core 1](https://rafikiscyent888.github.io/Face-off-A-Core-1/)
- [Face Off: A+ Core 2](https://rafikiscyent888.github.io/Face-off-A-Core-2/)
- [Face Off: Network+](https://rafikiscyent888.github.io/Face-off-Networking/)
- [Face Off: Security+](https://rafikiscyent888.github.io/Face-off-Security/)
- [Face Off: CySA+](https://rafikiscyent888.github.io/Face-off-CySA/)

**Live site:** https://rafikiscyent888.github.io/Face-Off-Games/

Plain HTML/CSS, no build step, no dependencies. Mobile-friendly.

## How the games run

Open a game on the projector and hit **Host a Game** — it puts a room code and
QR on screen. Students scan or type the code, pick a team, and get a buzzer.
Teams are eliminated round by round down to a head-to-head Lightning Final.

This page carries that note; the subject tiles do not. It earns its place here
because these are live sessions a teacher runs in front of a class, not links a
student clicks alone — arriving without knowing a projector is involved is the
one way to be surprised by them.

## Colour

The tile is Royal Green, `#15803d`. It was Royal Teal (`#0f766e`) until the
owner asked for green.

Worth knowing before anyone "fixes" it: the teal existed *because* the six
subject colours were all spoken for, and reusing one makes two unrelated tiles
read as related — the one thing a colour system exists to prevent. Green is now
in the command center grid three times (Network+, the A+ Core 1 sub-tile, and
this one). That is deliberate and owner-chosen, not a slip.

## Accessibility

Text meets **WCAG AAA** — 7:1 for body text, 4.5:1 for large text — verified by
screenshotting the rendered page and sampling the pixels actually painted under
each run of text, rather than by reading declared colours.

That distinction is not pedantry. The page ground is a gradient, so there is no
single declared background colour to read, and a checker that walks the cascade
looking for `background-color` sees `transparent` all the way to the root and
measures white text against white. It also caught something no amount of
reading would have: the bottom three links sat far enough down the gradient to
land at 6.82:1, under the floor, while the identical markup higher up the page
passed.

## Hosting

GitHub Pages, deployed from `main` / root — Settings → Pages → Source:
Deploy from a branch → `main` → `/ (root)`.

## Disclaimer

For educational purposes only. Not affiliated with, endorsed by, or
sponsored by CompTIA®. All trademarks belong to their respective owners.
