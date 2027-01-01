# Cleanly wiki

**Home** · [Quick start](Quick-start.md) · [Inputs and layers](Inputs.md) · [Settings](Settings.md) · [Results](Results.md) · [Limits](Limits.md) · [Cleanly](../README.md)

---

| Page | What is in it |
|---|---|
| [**Quick start**](Quick-start.md) | First steps on a render and on a plate, and what to change when the result is not right. |
| [**Inputs and layers**](Inputs.md) | What to plug in, and the layer names that are found. |
| [**Settings**](Settings.md) | Every setting of the five tabs, with its default. |
| [**Results**](Results.md) | Measures on CG renders, and pictures. |
| [**Limits**](Limits.md) | What Cleanly does not do. |

## Two engines

One node, two engines. The **source** menu at the top of the panel picks one.

| source | Made for | What to plug in |
|---|---|---|
| **Core (CG render, OIDN 3.0 alpha)** | CG renders and their light layers. A new node starts on it. | The render. Add albedo, normals and motion vectors when you have them. |
| **Spectral (camera)** | Anything filmed: cameras, phones, tape, film. | The footage, nothing else. |

**Core** cleans with a network of Intel's [Open Image Denoise](https://github.com/RenderKit/oidn) (OIDN) 3.0 alpha, the one
that works on a single picture. Intel's library of this alpha runs only on Intel graphics cards for now. So Cleanly has
its own implementation of the network, for NVIDIA cards and for the processor, checked against Intel's own code.
The weights of the network, which hold what it has learned, are those that Intel published, unchanged.
This implementation is not made or endorsed by Intel.

Core adds four things around the network:

- The picture is cleaned more than once, turned or mirrored another way each time, and the results are averaged. The
  **refine** menu says how many times.
- Up to 4 frames before and 4 after are moved onto the frame, and used where they agree with it. The **nearby frames**
  menu says how many. When the render has no motion vectors, Core searches the motion in the picture.
- Detail that comes back from frame to frame is kept. For this the frames are also cleaned together, by the network and
  by the part of Spectral that cleans each size of grain apart. A very small network of our own, learned on CG scenes,
  says how much of each to use.
- The finished picture is steadied with those of the frame before and of the frame after, where they show the same thing.
  The **unflicker** setting says how much.

**Spectral** is Cleanly's own engine. There is no OIDN in it. It reads the noise of every frame by itself, by brightness
and by size of grain. It also repairs old footage: rows of a tape that slipped sideways, light that pulses, dust and
scratches. What you get: even areas without grain or blotches, a picture that holds still from frame to frame, lines
that stay straight and whole, and detail at the strength it had in the shot. Nothing is sharpened unless you ask for it.

With both engines you can also show where the noise is: set **noise** to *Region* and drag a box onto a flat place.

## Features

- **Nearby frames:** each frame is cleaned with the ones around it, used only where they agree with it. The
  frames from the other side of a cut are left out.
- **Noise region:** the noise is read by itself. On a hard shot, box a flat place and the engine reads it there, once, for
  the whole shot.
- **Unflicker:** what still shimmers from one frame to the next is calmed with the help of the frames around. It is on by
  default, with both engines, and needs no motion vectors.
- **Frame flicker:** with Spectral, light that jumps, pulses or rolls through the picture in bands is evened out, in colour
  too and place by place. Frames are not blended for it, and there is no first pass to wait for. It is off until you ask for it.
- **Light layers:** up to 10 light layers of the EXR are cleaned with the beauty. When they add up to the beauty, Core
  makes their sum follow the cleaned beauty.
- **Repairs:** with Spectral, marks that are on one frame only, such as dust, are filled from the frames before and after.
  With both engines, tick **remove fireflies** to repair bright spots of 1 to some 5 pixels.
- **Grain and sharpening:** give back a share of the original grain, or sharpen by size of detail, without halos.
- **High values:** in scene linear, values above 1 are kept, and so are colours with one channel below 0.
- **No silent failure:** when the plugin, the beauty layer or a frame of the clip is missing, the render stops with a
  message.
