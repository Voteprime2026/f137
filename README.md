# f137.ai — The Climb

An interactive 3-D scale explorer: a time-ordered ladder of the things that
exist, from the Planck birth at the bottom to the electron freeze at the top,
measured in **spans**.

What makes it different from every other "powers of ten" visualization is the
**honesty layer** — each mark tells you how well the thing is known:

| mark | meaning |
|---|---|
| solid line, solid dot | measured, G-free |
| dashed line, hollow pulsing ring | G-referenced (length known only via measured G) |
| faded dot, dashed leader | **ghost** — predicted, formed, then removed; never observed |
| soft glowing dot | **fuzz** — dynamical mass; the cloud *is* the mass |

Drag to rotate, scroll to zoom. It resumes a slow auto-rotation when idle.

## Files

- `index.html` — the visualization; a single self-contained page
- `CNAME` — custom domain for GitHub Pages

## Notes

The page loads three.js (r128) from a CDN, so it needs a network connection.
Inlining the library is the first step toward an offline / installable version.
