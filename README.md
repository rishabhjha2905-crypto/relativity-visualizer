# Special Relativity Visualizer

An interactive Minkowski spacetime diagram built with plain HTML and JavaScript. Drag the β slider and watch two inertial reference frames update in real time.

## What it shows

- **Minkowski diagram** with rest frame S (blue) and boosted frame S′ (orange)
- **Lorentz boost slider** — adjust β = v/c from 0 to 0.99
- **Live quantities** — Lorentz factor γ, time dilation, length contraction, and rapidity update as you drag
- **Simultaneity lines** — constant t′ lines show how simultaneity differs between frames
- **Calibration hyperbolae** — the dashed curves that connect equivalent spacetime intervals across frames
- **Hover coordinates** — mouse over the diagram to see any event's coordinates in both S and S′

## The physics

In special relativity, two observers moving relative to each other disagree on both space and time measurements. The Lorentz transformation relates their coordinates:

```
x′  = γ(x − βct)
ct′ = γ(ct − βx)
```

where γ = 1/√(1−β²) is the Lorentz factor. On the Minkowski diagram, this shows up as the boosted frame's axes tilting toward the light cone (the yellow dashed lines at 45°) as β increases. The light cone itself stays fixed — light speed is the same in every frame.

## How to use it

Just open `index.html` in any browser. No installation, no backend, no dependencies.

Or visit the live version: [your-github-pages-link-here]

## Built with

Plain HTML, CSS, and Canvas API — no frameworks or libraries.

## Background

Built as a side project while taking PHYS 225 (Special Relativity) at UIUC. The goal was to make the abstract geometry of Minkowski diagrams actually interactive and visual.
