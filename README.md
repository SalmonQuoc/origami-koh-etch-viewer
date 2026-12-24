# See how KOH etches silicon, in 3D

[![Etch simulator: two silicon mesas whose corners are protected by beams, 18 minutes into a KOH etch](media/hero.jpg)](https://salmonquoc.github.io/origami-koh-etch-viewer/)

This repository holds an interactive web page for students of silicon bulk micromachining. Draw a mask, choose the wafer and the etchant, and watch which crystal planes appear, where the mask is undercut and when a structure is released.

**[Open the viewer](https://salmonquoc.github.io/origami-koh-etch-viewer/)** · **[Read the guide](docs/GUIDE.md)** · **[See how it was checked](docs/VALIDATION.md)**

[![CI](https://github.com/SalmonQuoc/origami-koh-etch-viewer/actions/workflows/ci.yml/badge.svg)](https://github.com/SalmonQuoc/origami-koh-etch-viewer/actions/workflows/ci.yml)
[![Licence: BSD 3-Clause](https://img.shields.io/badge/licence-BSD_3--Clause-blue.svg)](LICENSE)

It runs in the browser, with nothing to install. **It is a study aid, not official course material:** every number names its source, so check it against your own lecture notes.

## Example: protecting the corners of a mesa

KOH attacks the outer corners of a mesa quickly. A common remedy is to add beams to the mask, which are etched first and give the corner time. This mask was drawn in the viewer's mask designer:

<p align="center"><img src="media/etch.gif" width="720" alt="Animation of 40 minutes of etching: the beams shrink, then the mesa corners are attacked"></p>

![The same etch after 18 minutes without and with the beams: without them the corners are cut off](media/with_without_beams.jpg)

| After 19 min in 30 wt% KOH at 70 °C (15 µm deep) | Left mesa, sides along ⟨110⟩ | Right mesa, turned by 45° |
|---|---|---|
| Corner eaten without beams | 20 µm | 24 µm |
| Corner eaten with beams | 3 µm | 0 µm |
| Beams used up after about | 19 min (15 µm deep) | 37 min (29 µm deep) |

The right mesa keeps its corner points but not its shape: sides at 45° to the flat are undercut along their whole length, so the square turns into a cross. These are simulated values on a 1.75 µm grid, and the times still depend a little on the grid ([check log](tools/check-log-2026-12-24.md)).

**Try it:** download [corner-protection.svg](examples/corner-protection.svg) (or the [DXF](examples/corner-protection.dxf)), open the Etch simulator, delete the shapes of the example, choose ⛶ Designer → Import DXF/SVG, set the domain to 610 × 310 µm and press Run.

## What you can do

![Three scenes: the octahedron on a wafer, an etched pit, and the wafer map for finding the orientation](media/scenes.jpg)

| Scene | What it shows |
|---|---|
| **Model on wafer** | The {111} octahedron over a (100), (110) or (111) wafer. Click a face to see its trace and its angle |
| **Etched pit** | The pit under a mask opening at any time, from moving crystal planes |
| **Etch simulator** | A 3D etch of any mask, with 20 examples: cantilevers, bridges, mesas, trenches |
| **Corner lab** | A bare mesa corner next to a protected one |
| **Find orientation** | How to find the true crystal direction when the wafer flat is a few degrees off |

Below the scenes, the section *How it works* explains the chemistry, the etch rates, the 54.74° walls and the simulation, with questions to test yourself.

<p align="center"><img src="media/designer.jpg" width="760" alt="Mask designer with the corner-protection mask"></p>

The mask designer works like a small CAD program and reads and writes SVG and DXF. Pictures, STL surfaces and whole projects can be saved too. The [guide](docs/GUIDE.md) describes every function.

## How it was checked

| KOH 30 wt%, 70 °C | Simulated | Expected |
|---|---|---|
| Angle of the {111} walls, 2 µm grid | 54.69° | 54.74° |
| Depth after 60 min, 200 µm window, 2 µm grid | 47.56 µm | 47.82 µm |
| Sideways undercut at 45° after 40 min, 1 µm grid | 29.3 µm | 31.9 µm |

The expected depth and undercut follow from R(100) = 0.797 µm/min [1, Table 4.1, p. 87]. The etch kernel exists twice, in Rust and in JavaScript, and a test checks that both give identical results. Method, assumptions and all checks: [docs/VALIDATION.md](docs/VALIDATION.md).

## Known limits

- **Undercut is too small on coarse grids.** Walls at 45° lag by about two grid cells, so use a fine grid when undercut matters.
- **Corner bevels are about 5° too small**, because the rate table [1] has no {411} data.
- **Thin walls need at least 5 grid cells**, otherwise they thin or etch wrongly.
- **Some rates are assumptions**, for example EDP rates between the main planes. The page marks each of them.

## Planned

- **Version number from a version log**, so that every change to the page can be traced.
- **Bug reports with a bug code**, so that a reported error can be found again.
- **A feedback button** on the page.

Until then, please use the [issues](https://github.com/SalmonQuoc/origami-koh-etch-viewer/issues).

## Folders

| Path | Content |
|---|---|
| [`index.html`](index.html) | The viewer in one file, built from the folders below |
| [`src/`](src/) | Page, user interface (TypeScript) and the JavaScript etch engine |
| [`engine/`](engine/) | The etch kernel in Rust, compiled to WebAssembly |
| [`data/`](data/) | Etch rates and examples, with sources ([format](docs/DATA.md)) |
| [`examples/`](examples/) | The corner-protection mask as SVG and DXF |
| [`docs/`](docs/) | [Guide](docs/GUIDE.md), [method and checks](docs/VALIDATION.md), [sources](docs/references.md), [architecture](docs/ARCHITECTURE.md) |
| [`tests/`](tests/), [`tools/`](tools/) | Tests, accuracy scripts and check logs |
| [`media/`](media/) | Pictures on this page |

## Build it yourself

To use the viewer, open the link above or download `index.html`. It loads three.js and fonts from the internet; it sends no data ([SECURITY.md](SECURITY.md)). To change it you need Node.js 22 and Rust:

```
npm install
npx playwright install chromium
npm run check
```

This builds the page and runs all tests. Details: [CONTRIBUTING.md](CONTRIBUTING.md).

## Sources

The etch rates come from Pal and Sato [1]. The wafer frames, corner rules and alignment marks follow the lecture notes of Prof. Fan-Gang Tseng (NTHU).

1. P. Pal and K. Sato, *Silicon Wet Bulk Micromachining for MEMS*, 1st ed. Singapore: Jenny Stanford Publishing, 2017, doi: [10.1201/9781315364926](https://doi.org/10.1201/9781315364926).

All sources: [docs/references.md](docs/references.md). The 3D view uses [three.js](https://threejs.org/) (MIT licence).

## Author

Huu Quoc Anh Nguyen, undergraduate exchange student from the University of Science and Technology of Hanoi (USTH), Vietnam, at the Department of Engineering and System Science, National Tsing Hua University (NTHU), Taiwan, fall 2026. Interested in semiconductor process engineering.

I made this page as a study aid for ESS5850 Micro System Design and ESS 5810 Advanced Micro System Fabrication and Lab (Prof. Fan-Gang Tseng).

**AI use.** This viewer was written with AI help (Claude, by Anthropic). I chose the content and checked the numbers against the sources. The AI wrote most of the code.

**Found an error?** Please open an [issue](https://github.com/SalmonQuoc/origami-koh-etch-viewer/issues) with the scene, the settings and the source you compared with.

**How to cite.** H. Q. A. Nguyen, "Origami 3D viewer: KOH and EDP etching of silicon," National Tsing Hua University, Nov. 2026. [Online]. Available: https://github.com/SalmonQuoc/origami-koh-etch-viewer

## Licence

[BSD 3-Clause](LICENSE). You may use, change and share the viewer, also in courses and research, if you keep the copyright notice and the licence text. The cited books, papers and lecture notes are not part of this licence.
