# ninjafilm/colour

[Slayer Engine](https://github.com/slayer-engine) · [ninjafilm](../README.md)

Use `Develop(frame, exposure)` to make an sRGB image from linear light
with a hard clamp. For more room in the highlights, create a
`NewTone(exposure, knee, top, bloom)` and call its `Develop` method.
Set the knee between zero and one to enable the shoulder. Set the top
above one in post-exposure luminance. Bloom is a Gaussian spread with
its radius parameter expressed as sigma in pixels. Zero disables it.

A frame can come straight from a renderer or from a developed stock.
For stock exposure and display exposure together, see
[Film a frame](../doc/filming.md#adjust-exposure-and-projection).
For false-colour layers, start with [false.go](false.go). Image masks
and optional output grain are in [print.go](print.go).
