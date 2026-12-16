# OP–XY audio-reactive visualizer

A visualizer driven by the OP–XY's audio and track activity. Its two preset families are **MilkDrop** and **GeoSeq / Dots**.

- **MilkDrop** draws waveform and spectrum-driven scenes from the master or selected track.
- **Reflection, Gather, and Shear** draw reactive dot patterns.
- **GeoSeq Noise, Mesh, Orbit, and Fracture** draw track-driven geometry.
- **GeoSeq Matrix** provides matrix-specific controls. **GeoSeq Intersections** draws interacting track geometry. **Pitch and EQ** uses pitch and spectral input.

## Build the standalone package

You need Git, Python 3.11 or newer, and your own stock OP–XY OS **1.2.1** `os.ldr`. Clone this package and the pinned Open-XY **0.0.8** SDK into sibling directories. Store your stock image and build output outside the checkouts.

```sh
git clone https://github.com/pluto777111/opxy-visualizer.git
git clone https://github.com/etcetc000/open-xy.git
cd open-xy
git switch --detach 234a769bc985f2af1344799e4b6874141d20b373
git apply ../opxy-visualizer/patch/open-xy-0.0.8-visualizer.patch
python3 sdk.py toolchain fetch
python3 sdk.py build --extension ../opxy-visualizer/extension --stock-os /path/to/stock/os.ldr --profiling off --out /path/to/new-build
```

Use the Open-XY guide to install the entire generated `candidate/` folder and keep a copy of the stock image for recovery. The native build reproduced the firmware byte for byte from a fresh source compilation on Apple silicon. Device testing of this standalone package and Windows validation are pending. [Open-XY build and installation guide](https://github.com/etcetc000/open-xy/blob/234a769bc985f2af1344799e4b6874141d20b373/docs/build.md)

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

## Standalone controls

On an instrument track's **Envelope** page, press **Shift + M2** to enter the visualizer. Press **M2** or **Shift + M2** to close it. The standalone adapter reads track meters, waveforms, and the same played-note messages as the integrated visualizer. The gallery uses synthetic signals and notes. The controls depend on the selected preset.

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

The visualizer ships its own note receiver hook. The SDK host fixture `tests/fixtures/visualizer_notes.cpp` checks that played-note messages reach the telemetry used by the presets. Its hook sites overlap with Track Inserts. Combining those packages requires merging the SDK adapters.

The SDK patch includes Open-XY code under the [Open-XY MIT license](LICENSE-OPEN-XY).
