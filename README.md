# wunderbar — Bahnhof (Evoke 2005)

A from-scratch JavaScript/WebGL2 reconstruction of *BH-04: Wunderbar* by Bahnhof,
8th in the PC demo competition at Evoke 2005.

**[Watch it](https://jasper2-0.github.io/bahnhof_wunderbar/)** — WebGL2 required.
Browser autoplay policy means the demo waits for a click before it starts.

The original is a Direct3D 9 / HLSL program built on the Noir3D engine. Nothing here
emulates Direct3D: the engine, its scene graph, materials, renderer passes, stencil
shadows, particles, post-processing filters, the timeline and all 26 effects were
recovered from the executable and rewritten in plain ES modules, and the shader
bytecode the original actually ran is translated instruction for instruction to GLSL.
Arithmetic is float32 per operation, as the original's x87 ran it.

## How it was checked

The original was run under Wine with its clocks pinned, and its Direct3D calls were
recorded at 26 instants (21 on the release's own timeline, three on a timeline that
schedules the four effects the release builds but never shows, two at 1/60 s steps).
Run through the same clock schedule, this port submits the same draws — the same
shader bytecode, shader constants within a few float32 ulps, the same textures,
render state, vertex data and indices — and its picture is within 1.8 levels mean of
the original's screenshot at every one of them. The scheduler reproduces the author's
own run log line for line; meshes, generated textures and 387 mip levels are byte-
identical to the original's. The evidence, the gates and the notes are in the
[demoscene-restoration](https://github.com/Jasper2-0/demoscene-restoration) monorepo
under `productions/wunderbar/`.

## It runs at your display's resolution

The original ran 800x600, and `?scale=1` is that frame exactly — the configuration
every gate verifies. The **default is a remaster**: the same show drawn at the
canvas's size in device pixels (4:3, up to 2880x2160). Geometry, shadows, particles
and filters gain real detail; the 800x600 artwork (frames, overlays, credits) is
upsampled, because there is nothing finer to draw it from. Mosaic keeps its blocks
at their original on-screen size. A gate proves the remaster changes nothing at
scale 1: the frame is byte-identical to the pre-remaster port.

Press `f` for fullscreen — on a laptop that is what actually buys the pixels.

## URL parameters

| parameter | effect |
|---|---|
| `?scale=1` | the original 800x600 frame, as verified |
| `?scale=<n>` | render at 800n x 600n (1 to 8) |
| `?inspect=1` | install the shared tooling adapter; always 800x600 |

## What is not claimed

- No reference capture of the show as released exists yet; the port is checked
  against the original's own frames under Wine, at 26 instants, not continuously.
- Particle magnets, collision and cull planes are implemented from the code but no
  effect creates one, so nothing exercises them.
- The music is decoded by your browser, and the spectrum that drives some effect
  parameters is computed from that decode. The original's own decoder produced
  slightly different samples: at the recorded instants the resulting level differs
  by up to about 1.5e-6, which no one can see but which the verification does not
  accept, so the gates run on the original's decoded track (not shipped, 12 MB).

## Original credits

Code by **bälle** & **blöckchen**, graphics by **mädchen**, music by **skrebbel**.
Bahnhof is the joke-production alter ego of the Dutch group Solar; Pouet and Demozoo
credit skrebbel alone for everything, which is not right. These names describe the
original production; this reconstruction does not claim its authors' endorsement.
The original executable, artwork, design, text and music remain the property of
Solar/Bahnhof and their credited authors.

## Licence

The reconstruction code (`js/`) is MIT (see `LICENSE`). That covers the code and
nothing else: the original artwork, music, shaders and data under `assets/` are not
ours to license.
