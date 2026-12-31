# boral

boral is a TypeScript utility that inspects measured quantities for kibi tally issues and returns a precise exit code.

boral - kibi tally for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx boral sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, dimensionless ratios still need a stated base to compare.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
boral [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
boral [pass] quantity #2: dimensionless ratios still need a stated base to compare
boral [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
boral [pass] quantity #4: the abbreviation m can mean metre or minute depending on con
boral [note] quantity #5: US customary and imperial gallons differ by about 20 percent
boral [note] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
boral [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
boral [pass] quantity #8: dimensionless ratios still need a stated base to compare
boral [repair] quantity #9: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
