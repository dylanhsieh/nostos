# NOSTOS

A bow-first shooter set in the Odyssey. Land on an island, clear it, kill what is
waiting for you, walk back to your ship, and sail on.

**Play: https://dylanhsieh.github.io/nostos/**

Hold to draw — further is harder and hits harder, with a bonus window at the very
top. Let go to loose. Everything you see is drawn in code: no images, no models,
no fonts. Audio is ElevenLabs cues over a Web Audio synthesis fallback.

## Controls

|                  | keyboard + mouse | DualSense        | touch            |
|------------------|------------------|------------------|------------------|
| move / look      | WASD + mouse     | sticks           | thumbstick + drag |
| draw             | hold right mouse | **L2** (analog)  | hold **DRAW**    |
| loose            | let go, or left click | let go of L2, or **R2** | let go of DRAW |
| let the string down | **E**         | —                | —                |
| reload           | **R**            | **□**            | **R**            |
| get low          | **C**            | **L1**           | **LOW**          |
| arrowheads       | **1 2 3**        | D-pad            | **TIP**          |

## Built with

Three.js r170 from a CDN import map. One HTML file, no build step. The gate is
`tools/judges.mjs` in the source repo — 19 judges, 164 checks, run concurrently.
