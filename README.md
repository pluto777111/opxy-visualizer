# OP–XY audio-reactive visualizer

The integrated Open-XY build includes a visualizer driven by the OP–XY's audio and track activity. Its two preset families are **MilkDrop** and **GeoSeq / Dots**.

- **MilkDrop** draws waveform and spectrum-driven scenes from the master or selected track.
- **Reflection, Gather, and Shear** draw reactive dot patterns.
- **GeoSeq Noise, Mesh, Orbit, and Fracture** draw track-driven geometry.
- **GeoSeq Matrix** provides matrix-specific controls. **GeoSeq Intersections** draws interacting track geometry. **Pitch and EQ** uses pitch and spectral input.

## Animated preset examples

These 26 GIFs were rendered on the Mac from the visualizer code in the December 15 integrated build. Each uses the same synthetic audio, played notes, and track activity. The display animation comes from the implementation. The GIFs are host renders.

### GeoSeq / Dots

![GeoSeq Intersections animated example](previews/13-geoseq-intersections.gif)

![Pitch and EQ animated example](previews/18-pitch-and-eq.gif)

- [GeoSeq Fracture](previews/12-geoseq-fracture.gif)
- [GeoSeq Intersections](previews/13-geoseq-intersections.gif)
- [GeoSeq Matrix](previews/14-geoseq-matrix.gif)
- [GeoSeq Mesh](previews/15-geoseq-mesh.gif)
- [GeoSeq Noise](previews/16-geoseq-noise.gif)
- [GeoSeq Orbit](previews/17-geoseq-orbit.gif)
- [Pitch and EQ](previews/18-pitch-and-eq.gif)
- [Reflection - Gather](previews/19-reflection-gather.gif)
- [Reflection - Shear](previews/20-reflection-shear.gif)
- [Reflection](previews/21-reflection.gif)

### MilkDrop

![Aderrasi - Chromatic Abyss (Refined Abyss Mix) animated example](previews/01-aderrasi-chromatic-abyss-refined-abyss-mix.gif)

- [Aderrasi - Chromatic Abyss (Refined Abyss Mix)](previews/01-aderrasi-chromatic-abyss-refined-abyss-mix.gif)
- [AkashaDude & Geiss - DeltaTango](previews/02-akashadude-geiss-deltatango.gif)
- [Bmelgren & Krash - Rainbow Orb Peacock (Lonely Signal Gone Mad](previews/03-bmelgren-krash-rainbow-orb-peacock-lonely-signal-gone-mad.gif)
- [Bmelgren&krash-rainbo(unknowablemix1)](previews/04-bmelgren-krash-rainbo-unknowablemix1.gif)
- [Bmelgren&unchained-effort(remix)](previews/05-bmelgren-unchained-effort-remix.gif)
- [Cosmic Eclipse](previews/06-cosmic-eclipse.gif)
- [Ed - Nameless](previews/07-ed-nameless.gif)
- [Flexi - dont ask](previews/08-flexi-dont-ask.gif)
- [Geiss - Bipolar 3](previews/09-geiss-bipolar-3.gif)
- [Geiss - Many Colors 2](previews/10-geiss-many-colors-2.gif)
- [Geiss - Vapor Echo](previews/11-geiss-vapor-echo.gif)
- [Rovastar & Idiot24-7 - Juanita](previews/22-rovastar-idiot24-7-juanita.gif)
- [Rovastar - Voyage](previews/23-rovastar-voyage.gif)
- [Stahlregen - Eckshack's Eyeball (popped eyeball mix)](previews/24-stahlregen-eckshack-s-eyeball-popped-eyeball-mix.gif)
- [Zylot - Sinical](previews/25-zylot-sinical.gif)
- [bmelgren - Returning To Rovastar's Return To The Source](previews/26-bmelgren-returning-to-rovastar-s-return-to-the-source.gif)

MilkDrop preset titles credit their original authors. [projectM preset collection](https://github.com/projectM-visualizer/presets-cream-of-the-crop)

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

The December 15, 2026 integrated source targets Open-XY **0.0.8** and OP–XY OS **1.2.1**. This repository currently documents the sound-reactive display. The standalone build is pending.
