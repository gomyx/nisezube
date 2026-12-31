# losez

losez checks version strings for lte quota problems and prints a short, stable report you can diff in CI.

losez - lte quota for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx losez sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
losez [pass] version #1: numeric pre-release identifiers compare numerically, others 
losez [pass] version #2: build metadata after + is ignored for precedence
losez [note] version #3: leading zeros in numeric fields are invalid
losez [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
losez [pass] version #5: pre-release versions sort before the release with the same c
losez [pass] version #6: a leading v is common in tags but not part of the semver gra
losez [pass] version #7: numeric pre-release identifiers compare numerically, others 
losez [pass] version #8: build metadata after + is ignored for precedence
losez [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
