# Package guide

[Slayer Engine](https://github.com/slayer-engine) · [ninjafilm](../README.md)

Start at the root package for `Stocks` and `Roll`. The packages below
have separate entry points for working with film, cameras, and light.

| Package | What it owns |
| --- | --- |
| [frame](../frame) | Row-major linear RGB with coverage and depth |
| [roll](../roll) | Exposure integration, seeded grain, and film transmission |
| [colour](../colour/README.md) | Display exposure, highlight roll-off, bloom, sRGB, false colour, masks, and optional output grain |
| [camera](../camera/README.md) | Elapsed-time camera paths and zooms |
| [film](../film) | Gauges, camera projections, rays, and lamp primitives |
| [lens](../lens) | Thin-lens geometry and time-integrated exposure, with average coverage and nearest sample depth |
| [emit](../emit/README.md) | Renderer-facing light source descriptions and evaluation |
| [lights](../lights) | Radiometric light primitives |
| [sensor](../sensor) | Light collection and spectral response |
| [maths](../maths) | Units and radiometric calculations used by light and sensor code |
| [shelf](../shelf) | Named stock descriptions built from the embedded tables |
| [data](../data/README.md) | Embedded stock tables, selected parameters, and parsers |
| [lay](../lay) | Stacked records and mosaic sites |
| [record](../record) | Sensitivity and development for one photosensitive layer |
| [span](../span) | Wavelength intervals and RGB-channel membership |
| [curve](../curve) | Exposure-to-density response |
| [crystal](../crystal) | Grain counts and statistical variation |
| [grain](../grain) | Seeded gradient noise for output grain |
| [hash](../hash) | Seeded randomness for the film model |
| [number](../number) | Numeric validation and helpers |
| [mocks](../mocks) | Generated test doubles |

The module uses Scrith for shared types, including vectors and linear
light. It pins its own versions of Scrith, libtheme-css, Celestial, and
Puzzlemouth in [go.mod](../go.mod). Puzzlemouth reads the chosen parameters
in [picked-numbers.yml](../data/picked-numbers.yml).
