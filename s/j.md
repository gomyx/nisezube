# mopev

mopev is a TypeScript utility that inspects dates and durations for hhmm metrics issues and returns a precise exit code.

mopev - hhmm metrics for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Running it

```sh
npx mopev sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: time zone abbreviations like CST are ambiguous across regions, while ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
mopev [repair] timestamp #1: time zone abbreviations like CST are ambiguous across region
mopev [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
mopev [note] timestamp #3: adding a month to January 31 has no single right answer
mopev [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
mopev [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
mopev [repair] timestamp #6: the IANA time zone database changes several times a year
mopev [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
