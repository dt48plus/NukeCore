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

**When the result is not right**

| What you see | What to change |
|---|---|
| Grain is left on a plate | Raise **denoise strength**, to about 1.4. With **control** on *Advanced* you can raise one size or one brightness only. |
| Noise is left on a render | Give Core the albedo and the normals, and keep **use nearby frames** on. |
| Almost all the noise is left on a render | The render was enlarged or softened before the node, and Core takes the spread noise for detail. Move Cleanly up, right after the Read. |
| Fine texture goes with the grain | Lower **denoise strength**, to about 0.7, or raise **keep detail**. |
| A still area boils or shimmers | Keep **use nearby frames** on and **unflicker** at 1. Then raise **noise tolerance**. On a plate you can raise **radius** too. |
| Moving detail smears | Lower **noise tolerance**. |
| A glint, a flash or the rain is gone from a plate | Set **dust and scratches** to 0. |
| A render loses fine texture | Check in the **Inputs** tab that albedo and normals were found. |
| White dots stay on a render | Tick **remove fireflies**. |
| It looks like plastic | Give a little grain back with **grain kept**. |
| Fine soft grain stays on smooth fog or on a plain sky in a render | Core did not find the pixel filter of the renderer there. Clean that layer with *Spectral*. |
