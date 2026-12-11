# ninjafilm/emit

[Slayer Engine](https://github.com/slayer-engine) · [ninjafilm](../README.md)

Use `NewPoint` for a point source and `Point.When` to evaluate it at a
scene time. Use `NewDistant` for parallel illumination. `NewBeam` and
`NewVolume` use a `Lit` point as the source and add spatial extent.

`Relative` and `RelativeTint` build band light from a temperature or
linear tint at a chosen luminance. `Described` and `Of` let a scene
object supply an emitter description. Renderer support for any given
source depends on the integration.

Start with [source.go](source.go), [point.go](point.go), and
[described.go](described.go).
