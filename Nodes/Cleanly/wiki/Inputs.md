# Inputs and layers

[Home](README.md) · [Quick start](Quick-start.md) · **Inputs and layers** · [Settings](Settings.md) · [Results](Results.md) · [Limits](Limits.md) · [Cleanly](../README.md)

---

| Input | What to plug in |
|---|---|
| **src** | The picture to clean. The only input you need. |
| **utility** | Optional, for Core. An EXR that holds albedo, normals and motion vectors, or some of them. Leave it empty when they are layers of src. |
| **mask** | Optional. Its alpha says where the cleaning applies. |

Core finds the layers by their names, in **utility** first, then in **src**. The **Inputs** tab writes what it found
beside each one, and lets you pick another.

| Layer | Names that are found | What it does |
|---|---|---|
| Albedo | `denoise_albedo`, `denoising_albedo`, `diffuse_albedo`, `albedo`, `diffuse_color`, `diff_col` | The surface colour without light. With it, Core can tell texture from noise. |
| Normals | `denoise_normal`, `denoising_normal`, `N`, `nn`, `normal`, `normals` | The direction of each surface. They keep bumps, and the edges between objects. Used only together with an albedo. |
| Motion vectors | `motion_vector`, `motion_vectors`, `motion`, `vector`, `mv`, `velocity`, `motion_extra`, or Nuke's `forward` and `backward` | Where each point goes from one frame to the next. XY points to the previous frame, ZW to the next. A single pair is enough. |

- **Albedo and normals:** give Core both when you can, as clean as you can and rendered with the same pixel filter as
  the picture. An albedo alone helps too. Normals alone are not used. On metals, an albedo that holds their colour, such
  as a denoising albedo, does better than a diffuse colour, which is black there.
- **Motion vectors:** in pixels or in screen units, with either sign. Cleanly finds out on each frame. When they do not
  fit the picture, Core leaves them out and searches the motion itself. They are best when the camera or the scene moves. A
  locked camera is recognised without them, so that noise is not taken for motion.
- **Samples:** keep more of them where there is motion blur, hair or smoke.
- **Seed:** let the renderer change its noise on every frame. When the noise is the same on every frame, the frames
  around bring nothing new. Core sees it, and does not take that noise for detail.
- **Light layers:** tick **clean light layers** and list them. With Core they use the albedo, normals and motion
  vectors of the beauty. With Spectral each layer is cleaned like a picture of its own.
- **Alpha:** it passes through untouched, unless you tick **denoise alpha**. Both engines clean it, along the edges of the beauty.
- **Handles:** the first and last frames of a clip have fewer frames around them. Keep handles if you can. Core
  needs half of **nearby frames** on each side, and one more for **unflicker**: 3 on a new node, 5 at *8 frames*.
  Spectral reads 10 frames before and 7 after at the default **radius**,
  12 and 9 on a tape, and more when frames are repeated. With **frame flicker** it is 12 more on each side.
