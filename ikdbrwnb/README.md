# bodol

bodol is a TypeScript utility that inspects measured quantities for decade health issues and returns a precise exit code.

bodol - decade health for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

It is easy to assume this is solved. It is not: dimensionless ratios still need a stated base to compare, while the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx bodol sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
bodol [pass] quantity #1: dimensionless ratios still need a stated base to compare
bodol [note] quantity #2: the abbreviation m can mean metre or minute depending on con
bodol [pass] quantity #3: US customary and imperial gallons differ by about 20 percent
bodol [note] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
bodol [repair] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
bodol [repair] quantity #6: floating-point rounding makes repeated unit conversion drift
bodol [repair] quantity #7: dimensionless ratios still need a stated base to compare
bodol [pass] quantity #8: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bodol only handles decade health for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
