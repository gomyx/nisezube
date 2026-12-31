# cosit

I wrote cosit after the third time tzname listing in dates and durations broke a release; it is one TypeScript file.

cosit - tzname listing for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cosit sample.time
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
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Leap seconds exist in UTC but most systems ignore them. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
cosit [note] timestamp #1: leap seconds exist in UTC but most systems ignore them
cosit [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
cosit [note] timestamp #3: adding a month to January 31 has no single right answer
cosit [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
cosit [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
cosit [note] timestamp #6: the IANA time zone database changes several times a year
cosit [note] timestamp #7: leap seconds exist in UTC but most systems ignore them
cosit [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
cosit [pass] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

cosit only handles tzname listing for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
