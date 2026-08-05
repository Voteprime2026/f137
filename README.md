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

**Only vertical position is quantitative.** Height is the span coordinate, and
the helix makes exactly one turn per span, so a mark's longitude is the
fractional part of its span. The radius — the flare of the funnel — is stylized
and carries no meaning.

## Files

- `index.html` — the visualization
- `three.min.js` — three.js r128, vendored locally (r128 specifically: later
  versions removed APIs this file uses)
- `CNAME` — custom domain for GitHub Pages

## Notes

No CDN, no build step, no external requests — the page is these two files and
runs offline once loaded.
