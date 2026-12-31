# tuloc

tuloc exists because feature rating on version strings kept going wrong in our scripts.

tuloc - feature rating for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx tuloc sample.semver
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
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: a leading v is common in tags but not part of the semver grammar, while numeric pre-release identifiers compare numerically, others lexically.

## What it catches

- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.
- Leading zeros in numeric fields are invalid.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid.

## Sample output

```
tuloc [note] version #1: a leading v is common in tags but not part of the semver gra
tuloc [repair] version #2: numeric pre-release identifiers compare numerically, others 
tuloc [note] version #3: build metadata after + is ignored for precedence
tuloc [note] version #4: caret ranges treat 0.x versions differently from 1.x and abo
tuloc [note] version #5: pre-release versions sort before the release with the same c
tuloc [pass] version #6: leading zeros in numeric fields are invalid
tuloc [pass] version #7: a leading v is common in tags but not part of the semver gra
tuloc [note] version #8: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
