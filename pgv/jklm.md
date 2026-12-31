# hilef

hilef checks YAML documents for folded rollup problems and prints a short, stable report you can diff in CI.

hilef - folded rollup for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Running it

```sh
npx hilef sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, while anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Tabs are not allowed for indentation, only spaces.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N documents |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Tabs are not allowed for indentation, only spaces.

## Sample output

```
hilef [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hilef [pass] document #2: anchors and aliases can expand exponentially (the billion la
hilef [pass] document #3: the Norway problem: unquoted NO, off and y become booleans u
hilef [pass] document #4: a document can hold several streams separated by ---
hilef [pass] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hilef [pass] document #6: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hilef only handles folded rollup for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
