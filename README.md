# 4D Polytope Viewer

A stereoscopic viewer for four-dimensional polytopes that runs in the browser without installation.

**Live:** https://casimirkapazi.github.io/4D-polytope-viewer

The picture shows two images side by side. Cross your eyes until they merge into one central image to see it in depth.

## Polytopes

- The six regular 4-polytopes: 5-cell, tesseract, 16-cell, 24-cell, 600-cell, 120-cell
- Uniform: 48-cell (bitruncated 24-cell), snub 24-cell, omnitruncated 5-cell
- Disphenoidal 288-cell
- Root polytopes: A4, B4/C4, and the E8 roots projected to 4D

The omnitruncated 5-cell is the permutohedron of order 5. Its vertices are the 120 rankings of five candidates at their Borda score vectors, and its edges swap two adjacent candidates, so path length is the Kendall tau distance.

## Features

- 4D rotation in all six coordinate planes, with adjustable and optionally drifting speeds
- Perspective, orthographic, stereographic (3-sphere) and 3D-hyperplane projections
- Decompositions into inscribed polytopes, e.g. 24-cell triality, the 25 24-cells of the 600-cell, rankings grouped by winner or loser
- Cell highlighting, lattice tilings, coordinate axes, vertex trails
- Coloring by w coordinate or hexachromatic (one color angle per eye)

## Controls

Drag in the left half to rotate in XY/XZ and in the right half for YZ/YW; hold Shift for XZ/XW and YW/ZW. The mouse wheel zooms. Double-click toggles fullscreen.

| Key | Action | Key | Action |
|---|---|---|---|
| Space | pause / resume | R | reset rotation |
| F | fullscreen | ← → | previous / next polytope |
| D | next decomposition | C | cell highlighting |
| P | 3D projection | A | axes |
| H | hexachromatic | G | gradients |
| L | lattice | T | trails |
| M | speed mutation | O | orthographic |
| S | 3-sphere view | | |

## License

GNU General Public License v3.0 or later, see [LICENSE](LICENSE).
