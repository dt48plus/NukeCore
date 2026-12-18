# ScaleTree

**Spreads, tightens, flips, lines up, spaces and separates the selected nodes of Nuke.** Drag a slider and the nodes follow
live around the pivot you chose. Each node keeps its size; only the space between them changes.

| Before | After ScaleTree (Horizontal x2) |
|---|---|
| ![The comp before](images/before.png) | ![The same comp spread out](images/after.png) |

`v1.0.0` · Nuke 16.0 and later · free · by **Ilhan Turan** ([ilhanturan.fr](https://ilhanturan.fr))

**[Download ScaleTree v1.0.0](../../../../releases/tag/ScaleTree-v1.0.0)**

---

## Use it

1. Select the nodes.
2. Menu bar: **dt48plus_sh > ScaleTree**
3. Pick the axis (**Both**, **Horizontal** or **Vertical**), then drag **Scale**. The nodes follow while you drag;
   the slider comes back to 1 when you let go, so the next drag starts from where the nodes are now.

One undo (Ctrl+Z) takes back a whole drag. The window shows how many nodes are selected.

## Settings

<img src="images/window.png" alt="The Scale tab" width="300" align="right">

**Scale tab**

- **Both, Horizontal, Vertical:** the axis Scale works on.
- **Scale:** drag from 0 to 3. Type a factor in the field (5, 0.3, -1) to use it once.
- **The grid:** the point of the selection's box the nodes scale around: a corner, the middle of a side or the
  centre. Keys 1 to 9 pick it as on the numeric keypad.
- **Flip horizontal, Flip vertical:** mirror the selection around that point.

<br clear="right">

<img src="images/window_align.png" alt="The Align tab" width="300" align="right">

**Align tab**

- **The grid:** the same point, shared with the Scale tab.
- **Align on column:** the nodes lined up on the point's column (left, centre or right of the box).
- **Align on row:** on its row (top, middle or bottom).
- **Spacing > Horizontal, Vertical:** the centres evenly spaced between the two outer ones. Nodes on the same line
  move together.
- **Spacing > Separate:** nodes that touch or overlap pushed apart, 10 px at least between them. Each one moves just
  enough, from the top down; nodes already apart and Backdrops stay.
- **Spacing > Snap:** the centres go on Nuke's grid (Preferences > Node Graph).

<br clear="right">

**Customize tab:** the look, and two options:

- **Backdrop contents:** a selected Backdrop brings the nodes inside it, selected or not.
- **Snap to grid:** after each scale, the centres go on Nuke's grid.

ScaleTree remembers its settings and its window size. The window follows its width: make it wider and the tabs and
buttons grow with it.

## What it does

- **Nodes keep their size:** only their places change. Wires, knobs and the selection stay as they were.
- **Backdrops keep their margins:** a selected Backdrop is resized so that its edges stay at the same distance from
  its nodes.
- **Works inside Groups:** it acts on the Node Graph you clicked last.

## Install

1. Download `ScaleTree-v1.0.0.zip` from the [release](../../../../releases/tag/ScaleTree-v1.0.0) and unzip it.
2. Copy the `dt48plus_sh` folder of its `.nuke` folder into your own `.nuke` folder.
3. First dt48plus shelf tool only: add `nuke.pluginAddPath('./dt48plus_sh')` to `.nuke/init.py`.
4. Restart Nuke.

Details on the [Shelf](../README.md#install) page.

The idea comes from W_scaleTree by Wouter Gilsing; ScaleTree is a new tool written from scratch.
