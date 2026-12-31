# vamag

vamag exists because octint coverage on TOML files kept going wrong in our scripts.

vamag - octint coverage for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Running it

```sh
python -m vamag sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0.

## Sample output

```
vamag [note] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
vamag [repair] table #2: dotted keys and table headers can define the same table in c
vamag [note] table #3: local date-times carry no offset and are easy to misread as 
vamag [repair] table #4: integers are 64-bit, so larger values must be strings
vamag [pass] table #5: a table cannot be defined twice, even with the same keys
vamag [repair] table #6: inline tables cannot span multiple lines in TOML 1.0
vamag [note] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
vamag [pass] table #8: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vamag only handles octint coverage for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
