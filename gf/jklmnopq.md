# cavas

I wrote cavas after the third time civil listing in dates and durations broke a release; it is one TypeScript file.

cavas - civil listing for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, the IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cavas sample.time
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
cavas [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
cavas [repair] timestamp #2: the IANA time zone database changes several times a year
cavas [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
cavas [pass] timestamp #4: time zone abbreviations like CST are ambiguous across region
cavas [pass] timestamp #5: adding a month to January 31 has no single right answer
cavas [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
cavas [note] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
cavas [note] timestamp #8: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
