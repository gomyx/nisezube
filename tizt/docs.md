# vekib

vekib is a Python utility that inspects email addresses and headers for ruf breakdown issues and returns a precise exit code.

vekib - ruf breakdown for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Running it

```sh
python -m vekib sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters.

## Sample output

```
vekib [pass] address #1: plus addressing (user+tag) is supported by many providers bu
vekib [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
vekib [repair] address #3: display names with commas must be quoted
vekib [pass] address #4: a valid syntax says nothing about whether the mailbox exists
vekib [repair] address #5: the local part is case-sensitive by spec but almost never in
vekib [pass] address #6: header lines must be folded under 998 characters
vekib [note] address #7: plus addressing (user+tag) is supported by many providers bu
vekib [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
