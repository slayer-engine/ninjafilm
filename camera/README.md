# ninjafilm/camera

[Slayer Engine](https://github.com/slayer-engine) · [ninjafilm](../README.md)

Build a camera move with `Timed` for a fixed duration or `Travel` for
a speed in metres per second. Equal endpoints in a timed move produce
a hold. Call `Looking` on a move to animate its look target, including
a pan during a hold.

Pass continuous moves, a default look target, and an up vector to
`New`. Sample the path with `At(elapsed)` to get the camera transform.
Times outside the path hold the nearest endpoint. Sample a `NewZoom`
on the same clock to animate horizontal field of view in degrees.

See [path.go](path.go) and [zoom.go](zoom.go) for validation and easing.
