# vazuv

vazuv is a TypeScript utility that inspects YAML documents for flowseq scorecard issues and returns a precise exit code.

vazuv - flowseq scorecard for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vazuv sample.yaml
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
| `--limit N` | inspect at most N documents |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

The short version: the Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Also, tabs are not allowed for indentation, only spaces.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---.

## Sample output

```
vazuv [repair] document #1: the Norway problem: unquoted NO, off and y become booleans u
vazuv [repair] document #2: tabs are not allowed for indentation, only spaces
vazuv [repair] document #3: anchors and aliases can expand exponentially (the billion la
vazuv [note] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
vazuv [pass] document #5: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
vazuv [pass] document #6: a document can hold several streams separated by ---
vazuv [note] document #7: the Norway problem: unquoted NO, off and y become booleans u
vazuv [repair] document #8: tabs are not allowed for indentation, only spaces
vazuv [pass] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
