# ninjafilm

rg search terms: film stock, darkroom, shutter, grain, Roll, Stocks,
linear light, motion blur, gauge

The root package lists built-in stocks with `Stocks()` and loads a
seeded roll with `Roll(name, seed)`. Both return errors. The stock loader
assembles embedded tables from `data` using `shelf`. A loaded `roll.Roll`
develops linear frames, and `colour` maps linear light to display RGB.

Start with [stocks.go](stocks.go), the [filming guide](doc/filming.md),
or the [package guide](doc/layout.md).
