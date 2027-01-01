# Settings

[Home](README.md) · [Quick start](Quick-start.md) · [Inputs and layers](Inputs.md) · **Settings** · [Results](Results.md) · [Limits](Limits.md) · [Cleanly](../README.md)

---

Start with **denoise strength** and **keep detail**. Everything else can stay at its default. The panel shows the
settings of the engine you picked, and every one has a tooltip. Most settings that need another one are grey or hidden
while it is off.

## Cleanly tab

| Setting | Default | What it does |
|---|---|---|
| **source** | Core (CG render, OIDN 3.0 alpha) | What the picture is. *Core* is for CG renders, cleaned with the network of Open Image Denoise 3.0 alpha. Albedo, normals and motion vectors help it. *Spectral* is for anything filmed: it works from the picture alone. On camera footage Core leaves flicker, so use Spectral there. |
| **control** | Auto | Spectral only. *Auto*: every strength is set for you, and **denoise strength** and **keep detail** are enough. *Advanced*: opens one slider for each kind of noise. With all of them at 1 the picture is the same as in Auto. Back in Auto, they keep their values and are not used. |
| **input space** | scene linear (render) | How the picture arrives in the node. *scene linear*: EXR renders, and plates that Nuke has already linearized, which is the usual case. *display*: a picture that looks right in the Viewer without a viewer transform. The result comes back in the space you gave. |
| **noise** | Auto | Where the engine learns what the noise is. *Auto*: from the whole picture, by itself. Right for most shots. *Region*: from a flat place that you box. For a picture full of texture, a coarse or enlarged grain, colours that are not equally noisy, or a render whose pixel filter was not found. |
| **region** | around the middle | The box, with **noise** on *Region*, in pixels of src at full size. Drag it in the Viewer onto a place that is flat and even: a wall, a sky, a card out of focus. No edge, no texture, not black, not burnt out. 64 pixels a side or more is best, 32 is the least. The line below says what was read, or why the box cannot serve. The noise is then read as in *Auto*. |
| **on frame**, **current frame** | the frame shown | The frame on which the region is read: the one you look at when you place the box. The frame after it is read too: what both show is picture, not noise. When it is black, burnt out or from another shot, it is left out. The box is read once and holds for the whole shot. The button takes the frame you are looking at. |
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
| **frame**, **current frame** | the frame shown | The frame cleaned, with **frames** on *single frame*. The button takes the frame you are looking at. |
| **Cleanly v1.1.2 - by Ilhan Turan** | a button | Opens ilhanturan.fr. |

## Temporal tab

| Setting | Default | What it does |
|---|---|---|
| **use nearby frames** | on | Reads the frames before and after, moves them onto this one and cleans with all of them. Off: each frame is cleaned alone. |
| **nearby frames** | 6 frames | Core only. How many frames around this one help to clean it, half before and half after. They bring back detail and calm flicker. *2 frames* is the quickest. *8 frames* is the cleanest and the steadiest, for a last render. |
| **radius** | 2 (1 to 5) | Spectral only. How far the cleaning looks: 2 uses the 4 frames before and the 4 after. More: cleaner still areas, and slower. It reads a few more, to steady the picture and to find the dust. |
| **noise tolerance** | 0 (-0.5 to 1) | How different a nearby frame may be and still be used. Raise it if noise still boils. Lower it if moving detail smears. |
| **tracking in use** | a readout | Shows how the nearby frames are moved onto this one: by your motion vectors, or by optical flow, which is a search of the motion in the picture. Core checks the vectors on each frame and searches the motion itself when they do not fit the picture. The readout does not change then. |
| **skip near duplicates** | on | Spectral only. Leaves out nearby frames that are almost copies of this one: they bring the same noise again. Off, Nuke prepares fewer frames around each one (22, not 34), which saves time below a very heavy script. Turn it off only if no frame of the clip is there twice. |

## Detail tab

| Setting | Default | What it does |
|---|---|---|
| **grain kept** | 0 (0 to 1) | Share of the original grain given back, all sizes. A little avoids a plastic look. |
| **luma fine**, **luma medium**, **luma coarse** | 0 (0 to 1) | Core only. Share of the brightness grain given back, by size: 1 to 2 pixels, 3 to 6 pixels, larger. Added to **grain kept**. |
| **chroma fine**, **chroma medium**, **chroma coarse** | 0 (0 to 1) | Core only. The same for the colour noise. Rarely wanted. |
| **fine**, **medium**, **large** | 0 (0 to 2.5) | Sharpens the cleaned picture, by size: the finest detail, 1 to 2 pixels, 2 to 4 pixels. Start with **fine**. |
| **prevent over-sharpening** | on | Keeps each pixel within the range of the pixels next to it, so that no halo appears around edges. |

## Repair tab

| Setting | Default | What it does |
|---|---|---|
| **unflicker** | 1 (0 to 2) | Calms what still shimmers from one frame to the next, with the help of the frames around. 0 turns it off. 1: the usual choice. The finest detail stays as sharp as it is. 2: the strongest, with Core: for needles, leaves and thin edges that still shimmer at 1. It takes about a fifth more of the shimmer away there, not all of it. While the camera moves they come out a hair softer. With Spectral little changes over 1. It needs nearby frames, and with Core a keep detail over 0, but no motion vectors. It works under a locked camera too. With Core it also steadies reflections, which do not move with the surface they lie on. |
| **frame flicker** | 0 (0 to 2) | Spectral only. Evens out the light of unstable footage, in brightness and in colour: jumps of the exposure, the beat of lamps, bands that roll, a flicker in one place or in the shadows alone. A slow fade, a lamp that is switched on and what moves stay. 1 takes it out. Above 1, a jump of the exposure that stays is smoothed too, for a time-lapse. Check the flashes that are meant to be there: a weak one is evened out too. It looks 12 frames further on each side, so the first frame takes longer. At 0, a jump of a few percent on one frame alone still goes, as on old film, unless **unflicker** is at 0 too. It does nothing when **use nearby frames** is off. |
| **remove fireflies** | off | Repairs bright spots of 1 to some 5 pixels before the cleaning, in any colour, with the soft rim that the pixel filter of the renderer gives them. Lines, dashes, edges, and lights 3 pixels wide or more stay. One frame alone cannot tell a firefly from a real glint, a lamp or a dot of 1 or 2 pixels, and one that moves can blink: check with show repairs in the Viewer, and raise the threshold. |
| **repair dark pixels** | off | Repairs dark spots of 1 to some 3 pixels inside an even area. Lines and letters stay. With denoise alpha on, such holes in the alpha too. |
| **threshold (stops)** | 1.5 (1 to 8) | How far a lone pixel must be from what is around it, in stops: at 1.5, some three times as bright. A wider spot must stand out more, by up to 2 stops. Lower repairs more. 2 or 3 keeps more of the glints and the fine texture, but not a bright dot alone on a dark ground: that goes at any of them. |
| **keep energy** | 1 (0 to 1) | Core only. Share of the light taken from the fireflies that is given back around them: in a render it belongs to the scene. A lone one gives back only a little, so that no spot is left. It is grey while **remove fireflies** is off. |
| **strong median** | off | For what remove fireflies leaves: a median on top of it, by the rule and with the settings of the FireflyKiller gizmo. At the same settings it takes out all that the gizmo does, and gives no light back. It looks at the difference in light and not at what is around: the brighter the picture is exposed, the more it takes, and it softens fine texture. Leave it off if you can. |
| **size (pixels)** | 1 (1 to 3) | How wide the fireflies are that the median takes out. Raise it only if they are wider than a pixel: 1, 2 and 3 look at 3, 5 and 7 pixels a side. |
| **gain (bright ones)** | 0.5 (0 to 1) | Raise it until the bright fireflies are gone. 0 does nothing. |
| **gamma (weak ones)** | 0.5 (0.1 to 1) | Raise it for the weaker fireflies. It washes out detail with them. |
| **dust and scratches** | 1 (0 to 2) | Spectral only. Takes out marks that are on one frame only, such as dust, dots and scratches, and fills them from the frames before and after. Rows of a tape that slipped sideways are put back. 0: off, for the rows too. 1: careful, only the marks that are sure. 2: full strength, doubtful ones too, and some glints and thin moving things with them. A light that is on for one frame only can go too: check with **show repairs in the Viewer**, and use 0 for flashes, reflections and rain. |
| **interference** | 0 (0 to 1) | Spectral only. Removes fine, weak horizontal bands that come back every 2 to 30 rows or so. Wide bands that roll through the picture stay. Check fabric and stripes before you raise it. |
| **colour blotches** | 1 (0 to 1) | Spectral only. Removes the colour patches that are left after the cleaning. 1 is the normal result, 0 leaves them. |
| **show repairs in the Viewer** | off | Shows in white where pixels were repaired, instead of the picture: fireflies, dark pixels, dust and scratches. It follows the mask and **mix**. What changes the whole picture is seen with **view** on *removed noise*. Turn it off before you render. |

## Inputs tab

| Setting | Default | What it does |
|---|---|---|
| **beauty** | rgb | The layer of src to clean. The result goes back into the same layer. |
| **albedo** | none | Core only. The surface colour without light. Best together with the normals. On metals, an albedo that holds their colour, such as a denoising albedo, does better than a diffuse colour, which is black there. *none*: found by its name, in utility first, then in src. |
| **normal** | none | Core only. The direction of each surface. Used only together with an albedo. *none*: found by its name, in utility first, then in src. |
| **tracking** | Auto | Core only. *Auto*: motion vectors if utility or src has some, else optical flow. *utility RGBA*: the picture on utility is the vectors. *Optical flow*: vectors are ignored. Vectors are best when the camera or the scene moves. A locked camera is recognised without them. |
| **motion vectors** | none | Core only. XY points to the previous frame, ZW to the next. A single pair serves both ways. *none*: found by its name, in utility first, then in src. |
| **use albedo and normals** | on | Core only. They tell detail from noise. Best as clean as they can be, and rendered with the same pixel filter as the picture. Off: as if they were not there, for guides that do not belong to the picture. |
| **denoise alpha** | off | Cleans the alpha too, with both engines: hair, fog, motion blur. What is empty stays empty and what is full stays full. It adds to the render time. Leave it off when the alpha has no noise. For very thin leaves, Core keeps more of the alpha than Spectral. |
| **clean light layers (max 10)** | off | Off: only the beauty is cleaned, the other layers pass through. On: the layers listed below it are cleaned too. |
| **layers**, **choose...** | empty | The layers of src to clean, with spaces between them: light groups, diffuse, specular. Not for data such as position or depth. 10 at most. The button opens a list where you tick them. |
| **device** | auto (GPU, else CPU) | *auto*: the NVIDIA card (GTX 16, RTX 20 or newer). The CPU makes the frames that the card cannot, and the node says so. *CPU*: the processor only. *CUDA*: the card only, and an error instead of the CPU. |
| **GPU budget (MiB, 0 = auto)** | 0 | Most video memory the engine works in. The graphics driver, the repairs and the sharpening take some more beside it. 0: chosen for you. |
| **frame cache (MiB, 0 = auto)** | 0 | Most memory for the frames that the engine keeps between two renders. 0: chosen for you. The pictures read from Nuke are kept beside it: an eighth of the memory of the machine at most, given back two minutes after the last render. |
| **refresh report** | a button | Shows the memory used by the last frame. It renders nothing. |
