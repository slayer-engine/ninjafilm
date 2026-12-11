# Developing ninjafilm

[Slayer Engine](https://github.com/slayer-engine) · [ninjafilm](../README.md)

Run these commands from the ninjafilm road checkout. The module specifies
Go 1.27.4 in [go.mod](../go.mod). Use Game with support for the project's
[.game5](../.game5) layout. The commands below use the dependencies pinned
by this checkout, even if there's a Go workspace above it.

```sh
export GOWORK=off GOMAXPROCS=2 GOFLAGS=-p=1
game check
game test -- -race ./...
```

`game check` runs the project's formatting, vet, and test checks. To
iterate on one package, use `game test -- ./roll`. The source tree also
has tests behind the `draw` build tag. Run them explicitly with
`game test -- -tags=draw ./...`.

The `mocks` run uses the version of mockgen pinned as a Go tool in
`go.mod`. Run `game run mocks` after changing a mocked interface, then
review the generated changes under [mocks](../mocks).

## Add a stock

Add a row to [stocks.csv](../data/stocks.csv) and the corresponding
records to [records.csv](../data/records.csv). Use an existing gauge or
add one to [gauges.csv](../data/gauges.csv). Record the provenance and
any tuning choices in [Sources](../data/SOURCES.md).

Update the expected names in `TestTheShelfHoldsTheStocksOfTheHills` and
run the checks above. A stock using an existing layout and response
model can be defined in the tables. A new film process may need changes
to the model.
