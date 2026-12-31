# xogid

I wrote xogid after the third time cutoff coverage in dates and durations broke a release; it is one TypeScript file.

xogid - cutoff coverage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xogid sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

The short version: adding a month to January 31 has no single right answer. Also, leap seconds exist in UTC but most systems ignore them.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
xogid [note] timestamp #1: adding a month to January 31 has no single right answer
xogid [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
xogid [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
xogid [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
xogid [note] timestamp #5: the IANA time zone database changes several times a year
xogid [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
xogid [repair] timestamp #7: adding a month to January 31 has no single right answer
xogid [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
xogid [repair] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
