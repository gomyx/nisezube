# lamiv

I wrote lamiv after the third time fraction triage in TOML files broke a release; it is one Python file.

lamiv - fraction triage for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Running it

```sh
python -m lamiv sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: local date-times carry no offset and are easy to misread as UTC, while a table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
lamiv [note] table #1: local date-times carry no offset and are easy to misread as 
lamiv [note] table #2: a table cannot be defined twice, even with the same keys
lamiv [repair] table #3: dotted keys and table headers can define the same table in c
lamiv [note] table #4: inline tables cannot span multiple lines in TOML 1.0
lamiv [note] table #5: integers are 64-bit, so larger values must be strings
lamiv [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
lamiv [note] table #7: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
