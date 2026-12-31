# wohuv

wohuv checks dates and durations for microsec triage problems and prints a short, stable report you can diff in CI.

wohuv - microsec triage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx wohuv sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
wohuv [pass] timestamp #1: the IANA time zone database changes several times a year
wohuv [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
wohuv [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
wohuv [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
wohuv [note] timestamp #5: adding a month to January 31 has no single right answer
wohuv [pass] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
wohuv [note] timestamp #7: the IANA time zone database changes several times a year
wohuv [repair] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
wohuv [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wohuv only handles microsec triage for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
