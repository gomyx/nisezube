# muzuj

muzuj checks YAML documents for nullkey catalog problems and prints a short, stable report you can diff in CI.

muzuj - nullkey catalog for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. On top of that, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx muzuj sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
muzuj [repair] document #1: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
muzuj [note] document #2: tabs are not allowed for indentation, only spaces
muzuj [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
muzuj [note] document #4: a document can hold several streams separated by ---
muzuj [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
muzuj [note] document #6: anchors and aliases can expand exponentially (the billion la
muzuj [repair] document #7: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
muzuj [repair] document #8: tabs are not allowed for indentation, only spaces
muzuj [repair] document #9: the Norway problem: unquoted NO, off and y become booleans u
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
