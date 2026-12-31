# pihis

pihis exists because hat outline on version strings kept going wrong in our scripts.

pihis - hat outline for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, numeric pre-release identifiers compare numerically, others lexically.

## Running it

```sh
npx pihis sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Pre-release versions sort before the release with the same core version.
- Build metadata after + is ignored for precedence.
- Leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |

## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Leading zeros in numeric fields are invalid.

## Sample output

```
pihis [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
pihis [pass] version #2: numeric pre-release identifiers compare numerically, others 
pihis [pass] version #3: a leading v is common in tags but not part of the semver gra
pihis [repair] version #4: pre-release versions sort before the release with the same c
pihis [note] version #5: build metadata after + is ignored for precedence
pihis [pass] version #6: leading zeros in numeric fields are invalid
pihis [note] version #7: caret ranges treat 0.x versions differently from 1.x and abo
pihis [repair] version #8: numeric pre-release identifiers compare numerically, others 
pihis [repair] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

pihis only handles hat outline for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
