# micut

micut checks YAML documents for override layout problems and prints a short, stable report you can diff in CI.

micut - override layout for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

It is easy to assume this is solved. It is not: tabs are not allowed for indentation, only spaces, while a document can hold several streams separated by ---.

## Running it

```sh
npx micut sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Getting it

```sh
npm install github:gomyx/nisezube
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern).

## Sample output

```
micut [repair] document #1: tabs are not allowed for indentation, only spaces
micut [note] document #2: a document can hold several streams separated by ---
micut [pass] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
micut [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
micut [note] document #5: the Norway problem: unquoted NO, off and y become booleans u
micut [note] document #6: anchors and aliases can expand exponentially (the billion la
micut [repair] document #7: tabs are not allowed for indentation, only spaces
micut [repair] document #8: a document can hold several streams separated by ---
micut [repair] document #9: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

micut only handles override layout for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
