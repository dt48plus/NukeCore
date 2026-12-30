# Sort!

**Tidies the selected nodes of Nuke in one click.** Every input above its node, the B input straight above, the side
inputs level with their node, and Dots at the corners so that every wire is straight.

![Sort! tidying a comp in the Node Graph](images/sort.gif)

`v1.0.0` · Nuke 16.0 and later · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download Sort! v1.0.0](../../../../releases/tag/Sort-v1.0.0)**

---

## Before and after

| Before | After Sort! |
|---|---|
| ![The comp before](images/before.png) | ![The same comp after Sort!](images/after.png) |

## Use it

1. Select the nodes to tidy.
2. Menu bar: **dt48plus_sh > Sort!**
3. Press **Sort!** in the window.

One undo (Ctrl+Z) puts everything back. Running Sort! again on a tidy tree changes nothing.

<img src="images/window.png" alt="The Sort! window" width="308" align="right">

## Settings

- **Horizontal:** space between two nodes side by side, 10 to 300 px.
- **Vertical:** space between two rows of nodes, 20 to 300 px.
- **Space between setups:** a node with a side branch of 3 nodes or more pushes the node above it higher, so the
  branches of a column sit one under the other.
- **Soft sort:** the nodes stay where they are. Only Dots at the corners make the wires straight.
- **Hide long wires:** a wire longer than the limit (200 to 4000 px) is hidden. A Dot just before the input shows
  the name of its node.

Sort! remembers its settings.

<br clear="right">

## What it does

- **No wire goes up:** every node sits above all the nodes that read it.
- **B inputs make columns:** input 0 is straight above its node.
- **Side inputs stay on their side:** A, masks and the other inputs come in level with their node, left or right
  as they were.
- **Shared nodes are placed once:** a node read by several nodes keeps one place, and each extra wire runs along
  the gap between two rows.
- **Separate trees stay apart:** side by side, left to right as they were.
- **The top-left corner stays put**, so the tree does not jump away in the Node Graph.
- **Only places change:** wires, knobs and the selection stay as they were.
- **Backdrops:** a selected Backdrop is a block. Its nodes are sorted inside, and it is fitted around them. A Backdrop
  that is not selected stays as it is.

The Dots Sort! adds are called `SortDot1`, `SortDot2`... The next run reuses them and removes the ones it no longer
needs.

## Install

1. Download `Sort-v1.0.0.zip` from the [release](../../../../releases/tag/Sort-v1.0.0) and unzip it.
2. Copy the `dt48plus_sh` folder of its `.nuke` folder into your own `.nuke` folder.
3. First dt48plus shelf tool only: add `nuke.pluginAddPath('./dt48plus_sh')` to `.nuke/init.py`.
4. Restart Nuke.

Details on the [Shelf](../README.md#install) page.
