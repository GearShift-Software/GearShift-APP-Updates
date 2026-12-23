# GearShift hardware lists

GearShift detects your parts and looks them up in these files. Each file has a signature (`.sig`), and the app ignores a file whose signature does not match.

| File | What it holds |
| --- | --- |
| `gpus.json` | Overclock and undervolt starting values, safe limits, sources and known problems per graphics card |
| `gpuspecs.json` | Official graphics card specifications |
| `cpus.json` | Tuning tips, memory sweet spot, BIOS tips and known problems per processor |
| `cpuspecs.json` | Official processor specifications |
| `memory.json` | XMP, EXPO and memory stick advice |
| `boards.json` | Chipset features and BIOS menu names per motherboard maker |
| `perf.json` | Relative performance used for estimates |
| `shield.json` | Brand names and extra entries Shield uses to spot fake login pages |

Is a value wrong or your part missing? [Open an issue](https://github.com/GearShift-Software/GearShift-APP-Updates/issues) with a link to the source.
