![ninjafilm — The darkroom for Slayer. A stillhouse aisle on dusk stock.](doc/media/banner.png)

_The Stillhouse, developed on dusk stock from five shutter
samples._ [See the same shot on lantern.](doc/filming.md#the-same-shot-on-two-stocks)

# ninjafilm

[Slayer Engine](https://github.com/slayer-engine) ·
[Filming](doc/filming.md) · [Package guide](doc/layout.md) ·
[Developing](doc/checking.md)

ninjafilm is the photographic side of Slayer. Give it linear RGB frames
from your renderer and it can develop them with the grain, sensitivity,
and tonal response of a named film stock. Pass several renders from the
same shutter opening to get motion blur in the developed frame.

The Go module is `github.com/slayer-engine/ninjafilm`. Start with
`ninjafilm.Stocks()` to see what's loaded, `ninjafilm.Roll` to pick a stock,
and `colour.Develop` or `colour.Tone` to turn linear light into an image.

## Start here

- [Film a frame](doc/filming.md) with a complete Go example and notes on
  exposure, grain, and shutter samples.
- [How the film model works](doc/design.md) covers sensitivity, density,
  grain, and the assumptions behind the simulation.
- [Find a package](doc/layout.md) for camera moves, projections, frames,
  emitters, and the darkroom.
- [Run checks or add a stock](doc/checking.md) from a standalone checkout.
- [Check the data sources](data/SOURCES.md) for measurements, estimates,
  and values chosen for the model.
