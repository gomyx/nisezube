# fisew

fisew checks dates and durations for rfc2822 ranking problems and prints a short, stable report you can diff in CI.

fisew - rfc2822 ranking for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, the IANA time zone database changes several times a year.

## Running it

```sh
npx fisew sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
fisew [note] timestamp #1: adding a month to January 31 has no single right answer
fisew [note] timestamp #2: the IANA time zone database changes several times a year
fisew [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
fisew [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
fisew [pass] timestamp #5: time zone abbreviations like CST are ambiguous across region
fisew [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
fisew [pass] timestamp #7: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

fisew only handles rfc2822 ranking for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
