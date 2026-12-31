# ciroj

ciroj exists because mebibyte roster on measured quantities kept going wrong in our scripts.

ciroj - mebibyte roster for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. US customary and imperial gallons differ by about 20 percent. On top of that, Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Running it

```sh
npx ciroj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
ciroj [repair] quantity #1: US customary and imperial gallons differ by about 20 percent
ciroj [pass] quantity #2: Fahrenheit-Celsius conversion has an offset, so ratios do no
ciroj [repair] quantity #3: floating-point rounding makes repeated unit conversion drift
ciroj [repair] quantity #4: the abbreviation m can mean metre or minute depending on con
ciroj [pass] quantity #5: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ciroj only handles mebibyte roster for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

ciroj only handles mebibyte roster for measured quantities. Anything else is left to other tools.
