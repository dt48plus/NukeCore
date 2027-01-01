# Limits

[Home](README.md) · [Quick start](Quick-start.md) · [Inputs and layers](Inputs.md) · [Settings](Settings.md) · [Results](Results.md) · **Limits** · [Cleanly](../README.md)

---

- A scratch that stays at the same place for several frames is not removed.
- Very small things that move under heavy noise, such as sparks and rain, come out thinner.
- Footage that is almost clean already can lose a little of its finest texture. Lower **denoise strength** there.
- One frame alone, with no frames around it, gives a softer result than a sequence.
- The first frame you look at takes longest: Nuke has to make the frames around it too, about 20 in all with Spectral and
  7 with Core, 11 at *8 frames*, or 2 fewer with **unflicker** at 0. After that, each step needs one new frame. After a
  setting has changed, Core takes the frames it has read out of its memory and asks Nuke for nothing again.
- With Core, two things in a render can still shimmer: bright edges thinner than a pixel, and the reflection of something
  that moves while the camera stands still.
- With Core, a render of very few samples, about 4 a pixel, comes out 1 to 3 % darker than the finished render would be.
- Core leaves flicker on camera footage. Use Spectral there.
- In Nuke 16, an Expression above Cleanly that has `frame` in its formula stays on the first frame of a render. Put `frame`
  in the expression of a knob instead, render that part to files first, or use Nuke 17.
- What **frame flicker** takes out is most of a flicker, not always all of it. What is left shows most where two lamps beat on
  their own. Rolling bands go when there are up to five or so in the height of the picture; thinner ones stay. A real change of the light that comes and goes within a second is taken for
  flicker too.
- With Core, a place where all the light is below 0 comes out at 0. Spectral keeps it.
- Spectral can clean a render too, but it can take a full-frame render with a wide pixel filter for footage. Use Core
  for renders, and Spectral only where fine soft grain stays on fog or on a plain sky.
- Denoise a plate before you key it. Spectral can take footage that is already cut out, with a soft alpha, for a render,
  and cleans it less well.
- The graphics card must be an NVIDIA one: GTX 16, RTX 20 or newer. With an older one, another make or none, the processor
  does all the work and it takes longer.
- Windows only. It was tested on Windows 11, with one graphics card (GeForce RTX 4070 Ti) and with the processor alone.
