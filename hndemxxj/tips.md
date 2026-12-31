# qanuz

I wrote qanuz after the third time branchless sanity in version strings broke a release; it is one TypeScript file.

qanuz - branchless sanity for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, build metadata after + is ignored for precedence.

## Running it

```sh
npx qanuz sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
qanuz [repair] version #1: numeric pre-release identifiers compare numerically, others 
qanuz [pass] version #2: build metadata after + is ignored for precedence
qanuz [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
qanuz [repair] version #4: leading zeros in numeric fields are invalid
qanuz [note] version #5: pre-release versions sort before the release with the same c
qanuz [pass] version #6: a leading v is common in tags but not part of the semver gra
qanuz [repair] version #7: numeric pre-release identifiers compare numerically, others 
qanuz [repair] version #8: build metadata after + is ignored for precedence
qanuz [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qanuz only handles branchless sanity for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
