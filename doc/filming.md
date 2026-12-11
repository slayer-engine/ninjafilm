# Film a frame

[Slayer Engine](https://github.com/slayer-engine) · [ninjafilm](../README.md)

Render each shutter sample into a [frame.Frame](../frame/frame.go) with
linear RGB values. Give the samples to a roll, then apply a display
exposure to the developed transmission. Here's the whole path with a
single pixel in place of a renderer.

```go
package main

import (
	"image/png"
	"log"
	"os"

	"github.com/slayer-engine/ninjafilm"
	"github.com/slayer-engine/ninjafilm/colour"
	"github.com/slayer-engine/ninjafilm/frame"
)

func main() {
	stock, err := ninjafilm.Roll("ash", 1921)
	if err != nil {
		log.Fatal(err)
	}

	glimpse := frame.New(1, 1)
	glimpse.Set(0, 0, frame.NewPixel(0.125, 0.125, 0.125, 1, 2))
	printed, err := stock.Print(0, []*frame.Frame{glimpse})
	if err != nil {
		log.Fatal(err)
	}

	if err := png.Encode(os.Stdout, colour.Develop(printed, 2)); err != nil {
		log.Fatal(err)
	}
}
```

## Shutter samples

For motion blur, render the moving camera and scene at evenly spaced
instants inside the shutter opening. Pass the frames for one opening in
one call to `Print`. It averages RGB with equal weights before applying
the stock response. Coverage and depth come from the first sample.

For a time-integrated raw exposure with lens gathering, use
`lens.Thin.Expose`. It scales light by shutter duration and returns
mean coverage and nearest depth.

Keep the roll seed and frame number stable to reproduce the grain at
the same resolution. Change the frame number for each frame in a shot.

Every sample needs the same positive dimensions, one pixel value per
position, and finite RGB. A single sample works for a still. Check the
errors from `Roll` and `Print` before using either result.

## Pick a stock

`ninjafilm.Stocks()` returns the names in shelf order and an error if
the stock table can't be read.

| Stock | Response | Gauge |
| --- | --- | --- |
| `soot` | Blue-sensitive monochrome | Super 35 |
| `ash` | Blue- and green-sensitive monochrome | Super 35 |
| `smoke` | Pan-sensitive monochrome | Super 35 |
| `dusk` | Red/green two-colour response | Super 35 |
| `pollen` | Three-colour mosaic with visible texture and low transmission | Full frame |
| `lantern` | Three stacked dye records for colour slides | Full frame |

The gauge sets the physical width used for grain. Pixel dimensions come
from the input frame. At the same gauge, a wider render covers less film
per pixel and shows more grain.

## The same shot on two stocks

The Slayer Stillhouse, rendered with Metal and developed through both
stocks from the same five linear frames of an 8 mm sideways camera move. The near cask hoops
soften across the samples while the far windows stay legible. Both
prints use the stock's default rating and the same display exposure.

| `dusk` | `lantern` |
| --- | --- |
| ![Two-colour dusk print of the stillhouse aisle](images/stillhouse-dusk.png) | ![Three-colour lantern print of the same aisle](images/stillhouse-lantern.png) |

`dusk` prints warm wood rose and cool window light cyan. `lantern` keeps
more of the amber in the wood and blue in the windows.

## Adjust exposure and projection

Use `stock = stock.Rated(stops)` to change exposure before development.
Adding one stop doubles the input light, subtracting one stop halves
it, and each call sets the rating relative to the stock's default.
The stock curves use a linear middle grey of roughly 0.125, so an
18 percent grey card needs about half a stop less exposure to land at
the same point.

- `Print` returns linear transmission under a white projection lamp.
- Use `colour.Develop` for a hard clamp or `colour.NewTone` for a shoulder.
  For example, `colour.NewTone(4, 0.75, 4, 0).Develop(printed)` applies
  4× display exposure, starts highlight compression at 0.75, and maps a
  post-exposure luminance of 4 to white, with bloom disabled. Tune those
  settings to the shot.
- `stock.Clearest()` reports the stock's clear-film transmission and can
  help set the top as `exposure * stock.Clearest().Luminance()` when that
  value exceeds one.

A roll already adds film grain. Use output grain from `colour.Grained`
only when you want that additional effect. The [design guide](design.md)
covers the model's spectral and sharpness limits.

## White-card starting points

For a white card, these display exposures are useful starting points.
They are the values exercised by the white-card test fixture.

| Stock | Display exposure |
| --- | --- |
| `soot`, `ash`, `smoke` | 2 |
| `dusk`, `lantern` | 4 |
| `pollen` | 16 |
