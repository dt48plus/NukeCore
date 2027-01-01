# Quick start

[Home](README.md) · **Quick start** · [Inputs and layers](Inputs.md) · [Settings](Settings.md) · [Results](Results.md) · [Limits](Limits.md) · [Cleanly](../README.md)

---

**A render**

1. Put Cleanly right after the Read, before any resize or blur. Leave **source** on *Core*.
2. Albedo, normals and motion vectors in the same EXR are found by their names. If they are in another EXR, plug it
   in **utility**. The **Inputs** tab says what was found.
3. Set **view** to *before / after* to judge, then back to *result*.

**A plate**

1. Put Cleanly right after the Read, before any grade, resize or retime.
2. Set **source** to *Spectral (camera)*. Leave **input space** on *scene linear (render)* if Nuke linearized the
   plate when it read it, which is the usual case.
3. Judge it in motion, not on one frame.

**A large comp**

Do not put Cleanly at the end of one. It reads several frames to clean one, and Nuke has to work them all out.

1. Render what is above to EXR first, and put Cleanly on the Read of that render.
2. Render after Cleanly too, and go on from that second render: the rest of the comp then no longer waits for it.

If Cleanly has to stay inside the comp and a frame takes very long, Nuke may lack room for its cache. By default the
cache takes 50 % of the memory of the computer. Nuke empties it by itself, the oldest pictures first, so a comp that needs
more has the same nodes worked out again and again. If the computer has memory to spare, raise it in the preferences of Nuke:
`Preferences > Performance > Caching > comp cache size (%)`. Leave some memory for the other programs.

**When the result is not right**

| What you see | What to change |
|---|---|
| Grain is left on a plate | Raise **denoise strength**, to about 1.4. With **control** on *Advanced* you can raise one size or one brightness only. |
| Noise is left, or texture goes, on a shot full of texture or with a coarse grain | Set **noise** to *Region*, and drag the box in the Viewer onto a flat and even place, such as a wall or the sky. The line below the box says what was read there. |
| Noise is left on a render | Give Core the albedo and the normals, and put **nearby frames** on *8 frames*. |
| Almost all the noise is left on a render | The render was enlarged or softened before the node, and Core takes the spread noise for detail. Move Cleanly up, right after the Read. |
| Fine texture goes with the grain | Lower **denoise strength**, to about 0.7, or raise **keep detail**. |
| A still area boils or shimmers | Keep **use nearby frames** on and **unflicker** at 1. On a render, put **nearby frames** on *8 frames*. On a plate, raise **radius**. Then raise **noise tolerance**. On a render of thin leaves, needles or grass, raise **unflicker** over 1. |
| The light of a plate jumps or pulses, or bands roll through it | Raise **frame flicker** to 1. On a time-lapse whose exposure was changed on the way, go over 1. |
| Moving detail smears | Lower **noise tolerance**. |
| A glint, a flash or the rain is gone from a plate | Set **dust and scratches** to 0. |
| A render loses fine texture | Check in the **Inputs** tab that albedo and normals were found. |
| White dots stay on a render | Tick **remove fireflies**. If some are left, lower **threshold**, then tick **strong median**. |
| It looks like plastic | Give a little grain back with **grain kept**. |
| Fine soft grain stays on smooth fog or on a plain sky in a render | Core did not find the pixel filter of the renderer there. Set **noise** to *Region*, with the box on the fog or the sky, or clean that layer with *Spectral*. |
