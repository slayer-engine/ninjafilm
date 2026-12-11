# ninjafilm's design

[Slayer Engine](https://github.com/slayer-engine) · [ninjafilm](../README.md)

A renderer supplies linear light. ninjafilm gives that light the response
of photographic film: limited spectral sensitivity, a characteristic
exposure curve, and grain. It uses Scrith's maths and libtheme's colour
primitives and does not render geometry.

## Film for the hills

The stocks evoke the cameras carried into the hills: blue-sensitive plates,
red-sensitive black-and-white film, dyed mosaics, two-colour prints, and
later slides. They share one model:

1. Choose a stock by name and load a seeded roll.
2. Render the camera's view at instants during each shutter opening.
3. Give those renders to the roll to integrate and develop.

[Filming](filming.md) covers the calls. This document explains the model
behind them, including its approximations.

## Primitives

Each primitive has a package; [layout.md](layout.md) maps them.

- **span:** Meaning: Wavelength interval in whole nanometres; Basis: libtheme
  wavelengths

- **crystal:** Meaning: Developed grain, specified by diameter; Basis:
  Nutting's law

- **curve:** Meaning: Density as a function of exposure; Basis:
  Hurter-Driffield response

- **record:** Meaning: Sensitive span, image span, crystal, and curve; Basis:
  The preceding primitives

- **lay:** Meaning: Stacked records or a side-by-side mosaic; Basis: Seeded
  site selection

- **stock:** Meaning: Records and layout on a film gauge; Basis:
  `data/gauges.csv`

- **roll:** Meaning: A seeded stock with an exposure rating; Basis: Stock data
  and frame number


Stock names select table rows, not separate rendering algorithms. Adding a
stock changes data, while adding a new physical process may require code.

## Spectral sensitivity

A record responds to a wavelength span. The current RGB representation
approximates each channel as one monochromatic source at its dominant
wavelength: 611, 549, and 464 nm. These are computed from the intersection
of a ray from white through the primary with libtheme's spectral locus.

A channel exposes a record only when its wavelength lies inside that
record's span. Real reflected red light spans many wavelengths, so a stock
blind above 600 nm might still record some of it. This model records none.
Spectral-band input would allow the spans to replace that approximation.

## Exposure to density

The Hurter-Driffield curve relates density to logarithmic exposure, with a
roughly straight middle and curved ends. Here it is a logistic in log
exposure. Its middle slope and minimum and maximum densities come from
the stock data.

The model represents the projected positive: density falls as exposure
increases. For negative-and-print workflows, one effective positive curve
uses the combined slope, while grain follows the camera stock.

Reference exposure uses the grey halfway along libtheme's lightness scale.
When that grey is lit to reproduce itself, it falls at the curve's midpoint.
This is distinct from an 18% photographic grey card.

## Density to grain

Nutting's law (1913) relates density D over area A to N grains, each casting
shadow area a:

```text
D = log10(e) * N * a / A
```

For a pixel's film area, the model draws a grain count from a normal
distribution with mean N and standard deviation sqrt(N), then converts it back
to density. This approximates a Poisson count when N is sufficiently large.

Grain needs no separate strength control. Larger crystals or smaller film
areas per pixel produce fewer grains and greater variation. Roll seed,
site, and frame number make the variation reproducible.

The normal approximation becomes poor below roughly ten expected grains.
For crystals wider than a micrometre and pixels narrower than three
micrometres this matters; the supplied gauges approach that regime at
roughly 8,000 pixels across.

## Developed density to light

Each developed record attenuates light by `10^-density` within its image
span. Silver blocks all three RGB channels; dyes block only channels
within their spans. Transmission through stacked records multiplies.

For a mosaic, each site contains one record selected by the seeded hash.
Only channels within its window expose it, at full strength: the stock's
rating already includes input filtering. Output passes through that same
window, where the plate's transmission loss is applied.

Pixels larger than one mosaic element average the sites they cover.
Element width and plate transmission derive from two published parameters:
elements per square inch and the fraction of light transmitted.

## Model limits

- Toe and shoulder use the logistic shape, not measured stock-specific curves.
- Halation in the film base is omitted.
- Mosaic lampblack is represented only through overall transmission loss.
- Spatial sharpness follows the input render; no film MTF is applied.
- Tinted and toned prints are omitted because suitable published dye
  densities were not established.

[Sources](../data/SOURCES.md) distinguishes fetched, search-derived, recalled,
and chosen values. Those categories should not be treated as equally verified.

## Verification

The test suite uses reference cases and Rapid property tests.
See [Developing](checking.md) for the commands to run it.
