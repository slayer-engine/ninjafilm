# ninjafilm/lights

rg search terms: spectral power, watts per band, black body, Planck,
Emitter, Point, lamp power, star power, radio to gamma, Celestial bands

**What it is.** Absolute spectral power for lamps, stars, lasers and
other sources, in watts per Celestial band from gamma rays to radio.
`Planck(heat)` gives a black body's band powers; `Point` makes an
`Emitter` from a spectrum and a power. Colour conversion stays in
libtheme; only band power is computed here.

**Where it sits.** Imported by nothing but its own tests (measured). It
leans on `ninjafilm/maths` and Celestial's `bands`. Not to be confused
with `film.Emitter`, the lamps the tracer uses.

**Start reading at.** `lights.go`, the only source file.
