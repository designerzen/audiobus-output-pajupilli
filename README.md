# AudioBus Pajupilli instruments

Browser ports of Jyrki Alakuijala’s [Pajupilli](https://github.com/jyrkialakuijala/pajupilli) physical modelling instruments. The package runs its bundled WebAssembly in AudioWorklets and uses no sample libraries.

## Play in Harmoneasy

Add an output from **Synthesis** and connect a keyboard or MIDI source. Multi-model outputs have an **Instrument** selector.

| Output | Models |
| --- | --- |
| Bell Tree | Sixteen brass bells, playable as sweeps or individual strikes |
| Mallets | Marimba, xylophone, glockenspiel, celesta, music box, tubular bells |
| Hand Percussion | Three triangle sizes, cowbell, claves, wood blocks |
| Kalimba & Steel Pan | Kalimba, mbira, steel drums, agogô, tinkle bell |
| Vibraphone | Vibraphone |
| World Strings | Sitar, banjo, shamisen, koto |
| Electric Piano | Rhodes, Wurlitzer, clavinet |
| Concert Harp | Concert harp |
| Flutes | Concert, alto and bass flute, piccolo, soprano and alto recorder, ocarina, pan flute |
| Reeds | Clarinet, soprano through baritone saxophone, oboe, bassoon |
| Grand Piano | Grand, bright and upright piano, harpsichord |

## Use with AudioBus

The package exports TypeScript output classes and requires AudioBus 3.2.2 or later as a peer. Use a bundler that supports TypeScript and `new URL(..., import.meta.url)` assets. Playback requires WebAssembly and Web Audio with AudioWorklet support. Create or resume the audio context from a user gesture.

```ts
import { OutputMallets } from "audiobus-output-pajupilli"

const output = new OutputMallets({ audioContext, mixer, model: "Marimba" })
await output.connect()
await output.noteOn(60, 100)
```

Pass a mixer node to route audio into your host mix. The instance also accepts AudioBus commands through `sendCommand`. Call `destroy()` when you remove the output.

## Rebuild WebAssembly

The package ships the compiled assets. To regenerate an engine, install Zig 0.14.1 and run its build script with Node.js 22 or later, for example `node instruments/mallets/build.mjs`. Put `zig` on your PATH or set `ZIG` to its executable path. Each script fetches its pinned upstream source and regenerates the corresponding WebAssembly and any model data.

Bell Tree and Mallets use Pajupilli revision [ea2f583](https://github.com/jyrkialakuijala/pajupilli/commit/ea2f583d0d626fbbc1d06d41df80923f7604b8e5). The shared builder for the other engines pins [be6dd19](https://github.com/jyrkialakuijala/pajupilli/commit/be6dd19e1d16a1e3fd7cdb31730413336456cc4e).

## License

[Apache License 2.0](LICENSE), matching upstream Pajupilli. The browser port adapts the engine builds and adds WebAssembly entry points, AudioWorklet processors and AudioBus controls.
