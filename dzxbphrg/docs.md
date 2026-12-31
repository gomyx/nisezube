# regoj

regoj is a TypeScript utility that inspects YAML documents for flowseq lineage issues and returns a precise exit code.

regoj - flowseq lineage for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

The short version: a document can hold several streams separated by ---. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## Running it

```sh
npx regoj sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Tabs are not allowed for indentation, only spaces.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
regoj [pass] document #1: a document can hold several streams separated by ---
regoj [pass] document #2: anchors and aliases can expand exponentially (the billion la
regoj [pass] document #3: tabs are not allowed for indentation, only spaces
regoj [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
regoj [repair] document #5: the Norway problem: unquoted NO, off and y become booleans u
regoj [pass] document #6: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
regoj [note] document #7: a document can hold several streams separated by ---
regoj [pass] document #8: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

regoj only handles flowseq lineage for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
