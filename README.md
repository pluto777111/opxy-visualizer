# OP–XY audio-reactive visualizer

The integrated Open-XY build includes a visualizer driven by the OP–XY's audio and track activity. Its two preset families are **MilkDrop** and **GeoSeq / Dots**.

- **MilkDrop** draws waveform and spectrum-driven scenes from the master or selected track.
- **Reflection, Gather, and Shear** draw reactive dot patterns.
- **GeoSeq Noise, Mesh, Orbit, and Fracture** draw track-driven geometry.
- **GeoSeq Matrix** provides matrix-specific controls. **GeoSeq Intersections** draws interacting track geometry. **Pitch and EQ** uses pitch and spectral input.

## Controls in the integrated build

On an instrument track's **Envelope** page, open the insert view and use **Shift + M2** to enter the visualizer. Use **Shift + M2** again to close it. The mapping below depends on the selected preset.

| Control | Behavior |
| --- | --- |
| Shift + click encoder 1 | Switch between MilkDrop and GeoSeq / Dots. |
| Click encoder 1 | Pick a random MilkDrop preset or advance within Dots. |
| Shift + click encoder 2 | Toggle Track Reactivity. |
| Click encoder 2 during Track Reactivity | Cycle the five response-control pages. |
| Click encoder 3 in Dots | Toggle the selected-track waveform. |
| Click encoder 4 during Track Reactivity | Switch between preset and response controls. |
| Turn encoders 1–4 on a standard preset | Select preset, adjust sensitivity, choose the available source, and set preset advance. |
| Turn encoders 1–4 on standard geometry presets | Adjust Pull, Twist, Couple, and Memory. Matrix has its own controls. |
| Shift + turn an encoder in Dots or Track Reactivity | Adjust palette settings. |

Preset advance offers Off, 10 s, 20 s, 30 s, 60 s, and On Beat. The standard MilkDrop source selector switches between Master and Track. Dots can respond to all tracks.

## Build status

The December 15, 2026 integrated source targets Open-XY **0.0.8** and OP–XY OS **1.2.1**. This repository currently documents the sound-reactive display. The standalone build and implementation-rendered previews are pending.
