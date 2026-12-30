# Sort!

**Tidies the selected nodes of Nuke in one click.** Every input above its node, the B input straight above, the side
inputs level with their node, and Dots at the corners to keep the wires straight.

![Sort! tidying a comp in the Node Graph](images/sort.gif)

`v1.1.0` · Nuke 16.0 and later · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download Sort! v1.1.0](../../../../releases/tag/Sort-v1.1.0)**

---

## Before and after

| Before | After Sort! |
|---|---|
| ![The comp before](images/before.png) | ![The same comp after Sort!](images/after.png) |

The pictures of the graph are diagrams drawn from the places measured in Nuke.

## Use it

1. Select the nodes to tidy.
2. Menu bar: **dt48plus_sh > Sort!**
3. Pick **Full**, **In place** or **Soft**, then press **Sort!** in the window.

One undo (Ctrl+Z) puts everything back. Running Sort! again on a tidy tree changes nothing.

<img src="images/window.png" alt="The Sort! window" width="308" align="right">

## Three ways to sort

- **Full:** a new layout. B inputs in columns, the other inputs from the side, linked nodes close together.
- **In place:** your layout is kept. The nodes stay about where they are and are brought in line, with a Dot only where
  a wire has to turn.
- **Soft:** no node moves. Only Dots at the corners make the wires straight.

## Settings

- **Horizontal:** space between two nodes side by side, 10 to 300 px. Full only.
- **Vertical:** space between two rows of nodes, 20 to 300 px. Full only.
- **Hide long wires:** a wire longer than the limit (200 to 4000 px) is hidden. A Dot just before the input shows
  the name of its node.
- **Mirror selection:** left becomes right. The selected nodes, Dots and Backdrops swap sides, and the wires stay
  plugged.

Sort! remembers its settings.

<br clear="right">

## What it does

In **Full**:

- **Top to bottom:** a node sits above the nodes that read it. Now and then a side wire goes up to get round the
  others.
- **B inputs make columns:** input 0 is straight above its node.
- **Side inputs come from the side:** A, masks and the other inputs come in level with their node, on the side where
  they were when there is room.
- **Shared nodes are placed once:** a node read by several nodes keeps one place, and Dots carry the extra wires
  round the other nodes.
- **Separate trees stay apart:** side by side, left to right as they were.
- **The top-left corner stays put**, so the tree does not jump away in the Node Graph.

In every mode:

- **Your comp stays the same:** every input still reads the same node, and the selection does not change.
- **Expressions are safe:** a wire that an expression follows (`input.size`) never gets a Dot.
- **Backdrops** (Full and In place)**:** a Backdrop with sorted nodes in it is a block. Its nodes are sorted inside, and it is fitted around
  them. One that is not selected keeps its place when it holds other nodes, and its inside when that is already tidy.

A few wires can stay slanted, for example into a node with more than three inputs in use, or when a wire must not get
a Dot. The window says how many.

The Dots Sort! adds are called `SortDot1`, `SortDot2`... The next run reuses them and removes the ones it no longer
needs.

## Install

1. Download `Sort-v1.1.0.zip` from the [release](../../../../releases/tag/Sort-v1.1.0) and unzip it.
2. Copy the `dt48plus_sh` folder of its `.nuke` folder into your own `.nuke` folder.
3. First dt48plus shelf tool only: add `nuke.pluginAddPath('./dt48plus_sh')` to `.nuke/init.py`.
4. Restart Nuke.

Details on the [Shelf](../README.md#install) page.

## New in 1.1.0

- New layout engine for Full: more air between the trees, wires kept off the nodes, Dots of different nodes no longer
  on one line.
- **In place** mode.
- **Mirror selection** button.
- A wire that an expression follows never gets a Dot.
- A Backdrop that is not selected is respected.
- **Space between setups** is gone: Full does it by itself.
