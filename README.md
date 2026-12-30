# NukeCore

**dt · digital tools** for Nuke: free nodes and shelf tools by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr)).

Two kinds of tools live here:

- **Nodes** go in the Node Graph. Press Tab and type their name, or find them in the dt48plus toolbar.
- **Shelf tools** are commands in the **dt48plus_sh** menu of Nuke's menu bar. They act on your script for you:
  they arrange, rename or build nodes. Each one is a folder you drop into `.nuke`.

## Nodes

| Node | What it does | Nuke | Version | Nukepedia |
|---|---|---|---|---|
| [**Cleanly**](Nodes/Cleanly/README.md) | Denoiser for CG renders and camera footage, on the GPU or the CPU | 16.0+ | 1.0.2 | [page](https://www.nukepedia.com/tools/plugins/filter/cleanly/) |
| [**FractalNoise**](Nodes/FractalNoise/README.md) | Animated fractal noise: 17 fractal types, looping evolution, wind | 16.0+ | 1.1.0 | [page](https://www.nukepedia.com/tools/gizmos/draw/fractalnoise/) |
| [**P_FractalNoise**](Nodes/P_FractalNoise/README.md) | Fractal noise read at a position pass: it sticks to 3D renders | 16.0+ | 1.0.0 | [page](https://www.nukepedia.com/tools/gizmos/draw/p_fractalnoise/) |
| [**SmartGrade**](Nodes/SmartGrade/README.md) | Matches the colours of a shot to a reference, nine modes, bakes to native nodes | 16.0+ | 1.2.0 | [page](https://www.nukepedia.com/tools/gizmos/colour/smartgrade/) |
| [**TurbulentDisplace**](Nodes/TurbulentDisplace/README.md) | Fractal distortion: turbulence, bulges, twists, waves | 16.0+ | 1.0.0 | [page](https://www.nukepedia.com/tools/gizmos/transform/turbulentdisplace/) |
| [**Volumetrics**](Nodes/Volumetrics/README.md) | Volumetric light rays from a point, with colour selection | 16.0+ | 1.0.0 | [page](https://www.nukepedia.com/tools/gizmos/filter/volumetrics/) |

Each node is installed on its own: see its page.

## Shelf

| Tool | What it does | Nuke | Version |
|---|---|---|---|
| [**AutoTree**](Shelf/AutoTree/README.md) | Builds the comp tree of a CG render: light groups, materials or both, equal to the beauty | 16.0+ | 1.1.0 |
| [**Sort!**](Shelf/Sort/README.md) | Tidies the selected nodes: straight wires, even spacing, or your own layout brought in line | 16.0+ | 1.1.0 |
| [**ScaleTree**](Shelf/ScaleTree/README.md) | Spreads, tightens, flips, aligns and spaces the selected nodes around a pivot | 16.0+ | 1.0.0 |

Each shelf tool is installed on its own: see [Shelf](Shelf/README.md) for the install.

## Download

Everything is on the [Releases](../../releases) page.

## Licence

All nodes and tools are free for personal, student and commercial work, under the
[dt48plus Freeware Licence](LICENSE.md). Decompiling them or redistributing them is not allowed: link to this page
instead.
