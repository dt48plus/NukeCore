<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo_dark.svg">
    <img src="images/logo_light.svg" alt="Cleanly" width="440">
  </picture>
</p>

<p align="center">
  <b>A denoiser for Nuke.</b> Cleanly takes the noise out of CG renders and out of camera footage.<br>
  It keeps edges, fine texture and thin lines, and the picture stays steady from one frame to the next.
</p>

<p align="center">
  <b><a href="../../../../releases/tag/Cleanly-v1.0.0">Download v1.0.0</a></b> ·
  <a href="https://www.ilhanturan.fr/cleanly/cleanly">Website</a> ·
  <a href="#results">Results</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#settings">Settings</a> ·
  <a href="#install">Install</a>
</p>

![A noisy render on the left of the line, the same frame cleaned by Cleanly on the right](images/hero.png)

<p align="center">
  Nuke 16 and 17 · tested on Nuke 16.0 and 17.1, Windows 11 · NVIDIA GPU (CUDA), or CPU · free<br>
  by <b>Ilhan Turan</b> (<a href="https://ilhanturan.fr">ilhanturan.fr</a>)
</p>

---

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
- The 4 frames before and the 4 frames after are moved onto the frame, and used where they agree with it. When the
  render has no motion vectors, Core searches the motion in the picture.
- Detail that comes back from frame to frame is kept. For this the frames are also cleaned together, by the network and
  by the part of Spectral that cleans each size of grain apart. A very small network of our own, learned on CG scenes,
  says how much of each to use.
- The finished picture is steadied with those of the frame before and of the frame after, where they show the same thing.
  The **unflicker** setting says how much.

**Spectral** is Cleanly's own engine. There is no OIDN in it. It reads the noise of every frame, by brightness and by
size of grain, so you have no sample of noise to select. It also repairs old footage: rows of a tape that slipped
sideways, light that pulses, dust and scratches. What you get: even areas without grain or blotches, a picture that
holds still from frame to frame, lines that stay straight and whole, and detail at the strength it had in the shot.
Nothing is sharpened unless you ask for it.

## Results

### CG renders

Four CG scenes, 640×360, 8 frames each, rendered at 32 samples and compared with the same frames at 4096 samples.
PSNR in dB on the tonemapped image, average of the 8 frames. It says how close a picture is to the reference: higher
is better. All settings are at their defaults, so **refine** is on *2x*.

| What is plugged in | Detail | Depth of field | Fog | Interior | **Average** |
|---|---|---|---|---|---|
| Noisy input (32 samples) | 42.82 | 41.06 | 39.89 | 29.77 | 38.39 |
| Core, beauty only | 51.19 | 51.22 | 54.81 | 43.12 | 50.09 |
| Core, albedo + normals | 53.10 | 52.46 | 54.81 | 43.74 | 51.03 |
| Core, albedo + normals + motion vectors | 54.11 | 52.66 | 54.81 | 43.61 | **51.30** |
| Spectral, beauty only | 50.70 | 49.98 | 52.91 | 41.81 | 48.85 |

- Albedo and normals add 0.9 dB on average. Render them if you can.
- Motion vectors add 0.3 dB on average: +1.0 on Detail, +0.2 on Depth of field,
  0 on Fog and -0.1 on Interior.
- On a render, use Core even when the beauty is all you have. Spectral is there for footage.

The dB written on the three pictures below is that of the frame shown. The table gives the average of the 8 frames.

**Detail:** fine textures, and a floor with thin stripes.
![Detail: noisy, Cleanly, reference](images/compare_detail.png)

**Fog:** volumetric light (shown 1.5 stops brighter).
![Fog: noisy, Cleanly, reference](images/compare_fog.png)

**Interior:** caustics through glass, soft shadows.
![Interior: noisy, Cleanly, reference](images/compare_interior.png)

### Camera footage

**Footage:** a dark training simulator, lit by its screens (shown 2 stops brighter), and a young eagle with its wings
open (shown 1 stop brighter).
![Camera footage: as shot, and cleaned by Cleanly](images/compare_camera.png)

There is no score here: footage has no clean version to compare it with.

## Quick start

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

## Features

- **Nearby frames:** each frame is cleaned with the ones around it, used only where they agree with it. The
  frames from the other side of a cut are left out.
- **Unflicker:** what still shimmers from one frame to the next is calmed with the help of the frames around. It is on by
  default, with both engines, and needs no motion vectors.
- **Light layers:** up to 10 light layers of the EXR are cleaned with the beauty. When they add up to the beauty, Core
  makes their sum follow the cleaned beauty.
- **Repairs:** with Spectral, marks that are on one frame only, such as dust, are filled from the frames before and after.
  With both engines, tick **remove fireflies** to repair single pixels that are far too bright.
- **Grain and sharpening:** give back a share of the original grain, or sharpen by size of detail, without halos.
- **High values:** in scene linear, values above 1 are kept, and so are colours with one channel below 0.
- **No silent failure:** when the plugin, the beauty layer or a frame of the clip is missing, the render stops with a
  message.

## Inputs and layers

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
- **Alpha:** it passes through untouched, unless you tick **denoise alpha** (Core only).
- **Handles:** the first and last frames of a clip have fewer frames around them. Keep handles if you can: 5 frames on
  each side with Core, or 4 with **unflicker** at 0. Spectral reads 10 frames before and 7 after at the default **radius**,
  12 and 9 on a tape, and more when frames are repeated.

## Settings

Start with **denoise strength** and **keep detail**. Everything else can stay at its default. The panel shows the
settings of the engine you picked, and every one has a tooltip. Most settings that need another one are grey or hidden
while it is off.

### Cleanly tab

| Setting | Default | What it does |
|---|---|---|
| **source** | Core (CG render, OIDN 3.0 alpha) | What the picture is. *Core* is for CG renders, cleaned with the network of Open Image Denoise 3.0 alpha. Albedo, normals and motion vectors help it. *Spectral* is for anything filmed: it works from the picture alone. On camera footage Core leaves flicker, so use Spectral there. |
| **control** | Auto | Spectral only. *Auto*: every strength is set for you, and **denoise strength** and **keep detail** are enough. *Advanced*: opens one slider for each kind of noise. With all of them at 1 the picture is the same as in Auto. Back in Auto, they keep their values and are not used. |
| **input space** | scene linear (render) | How the picture arrives in the node. *scene linear*: EXR renders, and plates that Nuke has already linearized, which is the usual case. *display*: a picture that looks right in the Viewer without a viewer transform. The result comes back in the space you gave. |
| **denoise strength** | 1 (0 to 4) | How much noise goes. 0 leaves all of it, 1 is the normal result. The repairs that are on, such as **dust and scratches**, work at 0 too, but the rows of a tape that slipped stay where they are. With Spectral it multiplies the noise that was read on each frame: about 1.4 if grain is left, about 0.7 if fine texture goes with the grain, about 0.35 for a single frame full of texture. With Core, 1 is the whole result and more changes nothing. |
| **keep detail** | 0.5 (0 to 1) | More keeps fine texture, and a little noise with it. 0.5 is the normal result. With Spectral, less is smoother. With Core, less loses fine texture and takes out no more noise. There the detail comes from the nearby frames, so this does nothing when they are not used. |
| **mix** | 1 (0 to 1) | Blend of the input (0) and the result (1). The alpha of the mask input multiplies it. |

Noise by size, by brightness and from frame to frame: Spectral only, with **control** on *Advanced*.

| Setting | Default | What it does |
|---|---|---|
| **fine grain** | 1 (0 to 2) | Noise of 1 to 3 pixels. 0 leaves it as shot, 1 is automatic, 2 also takes what can still be seen of it on even areas. |
| **medium grain** | 1 (0 to 2) | Noise of 4 to 9 pixels, such as ripples and compression marks. 0 leaves it as shot, 1 is automatic, 2 cleans harder. |
| **coarse grain** | 1 (0 to 1) | Noise of 10 pixels and more. 0 leaves it as shot, 1 is automatic and the most. |
| **colour noise** | 1 (0 to 2) | Colour specks and small colour patches of all sizes. 0 leaves them as shot, 1 is automatic, 2 cleans harder. |
| **shadows**, **midtones**, **highlights** | 1 (0 to 2) | How hard the dark, the middle and the bright parts are cleaned. They multiply the sizes above. Raise **shadows** when noise is left in the dark only. |
| **small dots** | 1 (0 to 2) | Dots and specks that live on one frame only. 0 leaves them, 1 is automatic, 2 takes stronger ones too, and small glints with them. |

Colour and quality: Core only.

| Setting | Default | What it does |
|---|---|---|
| **luminance**, **chrominance** | 1 (0 to 1) | Share of the brightness correction, and of the colour correction, that is used on the beauty. 1 is all of it. |
| **refine** | 2x | How many times the picture is cleaned, turned another way each time, before the results are averaged. *2x*: the usual choice. Nearly the picture of 8x. *8x*: a hair more exact, for a last render. *1x*: the quickest, with more specks and less fine detail. |
| **filter noise** | auto (detect) | A wide pixel filter in the renderer spreads the noise over the pixels next to it, and that noise is then taken for detail. *auto* looks for this, undoes the filter before the cleaning and puts it back after. It does not undo a resize or a blur made before the node. *off* never does. |

Output: both engines.

| Setting | Default | What it does |
|---|---|---|
| **view** | result | *result*: the cleaned picture. *before / after*: the input on the left half, the result on the right half. *removed noise*: the input minus the result, four times stronger, around grey. Put it back on *result* before you render. |
| **frames** | all | The frames that are cleaned. The others pass through untouched and cost nothing. The frames around a cleaned one are still read. |
| **first**, **last** | from the script | The first and the last frame cleaned, with **frames** on *range*. They take the range of the script when you pick *range*. |
| **frame**, **current frame** | from the script | The frame cleaned, with **frames** on *single frame*. The button takes the frame you are looking at. |
| **Cleanly v1.0.0 - by Ilhan Turan** | a button | Opens ilhanturan.fr. |

### Temporal tab

| Setting | Default | What it does |
|---|---|---|
| **use nearby frames** | on | Reads the frames before and after, moves them onto this one and cleans with all of them. Off: each frame is cleaned alone. |
| **radius** | 2 (1 to 5) | How far the cleaning looks: 2 uses the 4 frames before and the 4 after. More: cleaner still areas, and slower. Core stops at 4 frames on each side, and reads one more for **unflicker**. Spectral reads a few more, to steady the picture and to find the dust. |
| **noise tolerance** | 0 (-0.5 to 1) | How different a nearby frame may be and still be used. Raise it if noise still boils. Lower it if moving detail smears. |
| **tracking in use** | a readout | Shows how the nearby frames are moved onto this one: by your motion vectors, or by optical flow, which is a search of the motion in the picture. Core checks the vectors on each frame and searches the motion itself when they do not fit the picture. The readout does not change then. |
| **skip near duplicates** | on | Spectral only. Leaves out nearby frames that are almost copies of this one: they bring the same noise again. |

### Detail tab

| Setting | Default | What it does |
|---|---|---|
| **grain kept** | 0 (0 to 1) | Share of the original grain given back, all sizes. A little avoids a plastic look. |
| **luma fine**, **luma medium**, **luma coarse** | 0 (0 to 1) | Core only. Share of the brightness grain given back, by size: 1 to 2 pixels, 3 to 6 pixels, larger. Added to **grain kept**. |
| **chroma fine**, **chroma medium**, **chroma coarse** | 0 (0 to 1) | Core only. The same for the colour noise. Rarely wanted. |
| **fine**, **medium**, **large** | 0 (0 to 2.5) | Sharpens the cleaned picture, by size: the finest detail, 1 to 2 pixels, 2 to 4 pixels. Start with **fine**. |
| **prevent over-sharpening** | on | Keeps each pixel within the range of the pixels next to it, so that no halo appears around edges. |

### Repair tab

| Setting | Default | What it does |
|---|---|---|
| **unflicker** | 1 (0 to 2) | Calms what still shimmers from one frame to the next, with the help of the frames around. 0 turns it off, and over 1 it changes little. It needs nearby frames, and with Core a **keep detail** over 0, but no motion vectors. It works under a locked camera too. With Core it also steadies reflections, which do not move with the surface they lie on. |
| **frame flicker** | 0 (0 to 1) | Spectral only. Evens out brightness jumps of the whole frame. A slow fade stays. Check the flashes that are meant to be there: a weak one is evened out too. At 0, a jump of a few percent on one frame alone still goes, as on old film, unless **unflicker** is at 0 too. It does nothing when **use nearby frames** is off. |
| **remove fireflies** | off | Repairs single pixels much brighter than what is around them, before the cleaning. A real glint one pixel wide is taken too: check with **show repairs in the Viewer**. |
| **repair dark pixels** | off | Repairs single dark pixels inside an even area. |
| **threshold (stops)** | 3 (1 to 8) | How far a pixel must be from what is around it to be repaired, in stops. Lower repairs more pixels. |
| **keep energy** | 1 (0 to 1) | Core only. Share of the light taken from the fireflies that is given back around them: in a render it belongs to the scene. A lone one gives back only a little, so that no spot is left. It is grey while **remove fireflies** is off. |
| **dust and scratches** | 1 (0 to 2) | Spectral only. Takes out marks that are on one frame only, such as dust, dots and scratches, and fills them from the frames before and after. Rows of a tape that slipped sideways are put back. 0: off, for the rows too. 1: careful, only the marks that are sure. 2: full strength, doubtful ones too, and some glints and thin moving things with them. A light that is on for one frame only can go too: check with **show repairs in the Viewer**, and use 0 for flashes, reflections and rain. |
| **interference** | 0 (0 to 1) | Spectral only. Removes fine, weak horizontal bands that come back every 2 to 30 rows or so. Wide bands that roll through the picture stay. Check fabric and stripes before you raise it. |
| **colour blotches** | 1 (0 to 1) | Spectral only. Removes the colour patches that are left after the cleaning. 1 is the normal result, 0 leaves them. |
| **show repairs in the Viewer** | off | Shows in white where pixels were repaired, instead of the picture: fireflies, dark pixels, dust and scratches. It follows the mask and **mix**. What changes the whole picture is seen with **view** on *removed noise*. Turn it off before you render. |

### Inputs tab

| Setting | Default | What it does |
|---|---|---|
| **beauty** | rgb | The layer of src to clean. The result goes back into the same layer. |
| **albedo** | none | Core only. The surface colour without light. Best together with the normals. On metals, an albedo that holds their colour, such as a denoising albedo, does better than a diffuse colour, which is black there. *none*: found by its name, in utility first, then in src. |
| **normal** | none | Core only. The direction of each surface. Used only together with an albedo. *none*: found by its name, in utility first, then in src. |
| **tracking** | Auto | Core only. *Auto*: motion vectors if utility or src has some, else optical flow. *utility RGBA*: the picture on utility is the vectors. *Optical flow*: vectors are ignored. Vectors are best when the camera or the scene moves. A locked camera is recognised without them. |
| **motion vectors** | none | Core only. XY points to the previous frame, ZW to the next. A single pair serves both ways. *none*: found by its name, in utility first, then in src. |
| **use albedo and normals** | on | Core only. They tell detail from noise. Best as clean as they can be, and rendered with the same pixel filter as the picture. Off: as if they were not there, for guides that do not belong to the picture. |
| **denoise alpha** | off | Core only. Cleans the alpha too, for hair, fog and motion blur. It adds to the render time. |
| **clean light layers (max 10)** | off | Off: only the beauty is cleaned, the other layers pass through. On: the layers listed below it are cleaned too. |
| **layers**, **choose...** | empty | The layers of src to clean, with spaces between them: light groups, diffuse, specular. Not for data such as position or depth. 10 at most. The button opens a list where you tick them. |
| **device** | auto (GPU, else CPU) | *auto*: the NVIDIA card (GTX 16, RTX 20 or newer). The CPU makes the frames that the card cannot, and the node says so. *CPU*: the processor only. *CUDA*: the card only, and an error instead of the CPU. |
| **GPU budget (MiB)** | 0 | The most video memory the engine works in. The graphics driver, the repairs and the sharpening take some more beside it. 0: chosen for you. |
| **frame cache (MiB)** | 0 | The most memory for the frames kept between two renders. 0: chosen for you. |
| **refresh report** | a button | Shows the memory used by the last frame. It renders nothing. |

## Install

1. Download `Cleanly-v1.0.0.zip` from the [release](../../../../releases/tag/Cleanly-v1.0.0) and unzip it. It holds
   `README.txt` and a `.nuke` folder.
2. Copy the `gizmos` folder inside it into your own `.nuke` folder (Windows: `C:\Users\<you>\.nuke`). Say yes if
   Windows asks to merge the folders.
3. Open `init.py` in your `.nuke` folder (create it if it does not exist) and add these lines. The first one is
   needed only once, for all your dt48plus nodes:
   ```python
   nuke.pluginAddPath('./gizmos/dt48plus')
   nuke.pluginAddPath('./gizmos/dt48plus/Cleanly')
   ```
4. Restart Nuke. Press Tab in the Node Graph and type `Cleanly`, or find it in the **dt48plus** menu of the Nodes
   toolbar.

```
.nuke/gizmos/dt48plus/
  menu.py                    the dt48plus menu of the Nodes toolbar
  dt48plus.png               its icon
  LICENSE.md                 the licence
  Cleanly/
    Cleanly.gizmo            the node
    Cleanly.png              its icon, with a larger copy
    knobs.json               its settings and their tooltips
    cleanly_gizmo.pyc        links its inputs and layers to the engine
    menu.py                  sets up its entry in the Nodes menu
    THIRD_PARTY_NOTICES.md   what Cleanly is built with
    Cleanly.ofx.bundle/      the engine, with the licence of OIDN and the notices
```

`menu.py`, `dt48plus.png` and `LICENSE.md` are the same in every dt48plus zip: replace them if Windows asks.
**Update:** close Nuke, delete `gizmos/dt48plus/Cleanly/`, then copy the new one. **Uninstall:** delete that folder and its
line in `init.py`.

Scripts that use the node open on any machine that has it installed.

## Limits

- A scratch that stays at the same place for several frames is not removed.
- Very small things that move under heavy noise, such as sparks and rain, come out thinner.
- Footage that is almost clean already can lose a little of its finest texture. Lower **denoise strength** there.
- One frame alone, with no frames around it, gives a softer result than a sequence.
- The first frame you look at takes longest: Nuke has to make the frames around it too, about 20 in all with Spectral and
  11 with Core, or 9 with **unflicker** at 0. After that, each step needs one new frame. With Core, the first frame after
  a setting has changed takes longer too.
- With Core, two things in a render can still shimmer: bright edges thinner than a pixel, and the reflection of something
  that moves while the camera stands still.
- With Core, a render of very few samples, about 4 a pixel, comes out 1 to 3 % darker than the finished render would be.
- Core leaves flicker on camera footage. Use Spectral there.
- With Core, a place where all the light is below 0 comes out at 0. Spectral keeps it.
- Spectral can clean a render too, but it can take a full-frame render with a wide pixel filter for footage. Use Core
  for renders, and Spectral only where fine soft grain stays on fog or on a plain sky.
- Denoise a plate before you key it. Spectral can take footage that is already cut out, with a soft alpha, for a render,
  and cleans it less well.
- The graphics card must be an NVIDIA one: GTX 16, RTX 20 or newer. With an older one, another make or none, the processor
  does all the work and it takes longer.
- Windows only. It was tested on Windows 11, with one graphics card (GeForce RTX 4070 Ti) and with the processor alone.

## Licence

Free for personal, student and commercial work, under the [dt48plus Freeware Licence](../../LICENSE.md).
Third-party components: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Credits

- Cleanly by **Ilhan Turan** · [ilhanturan.fr](https://ilhanturan.fr) · dt48plus.
- Core is built on Open Image Denoise 3.0 alpha: © Intel Corporation, Apache License 2.0.
- Spectral also uses a small neural network of our own. It was trained on frames of *Tears of Steel* with simulated
  noise: (CC) Blender Foundation | [mango.blender.org](https://mango.blender.org),
  [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
- Camera footage on this page: NASA, images.nasa.gov
