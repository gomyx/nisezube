# baqug

baqug checks email addresses and headers for ccaddr roster problems and prints a short, stable report you can diff in CI.

baqug - ccaddr roster for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m baqug sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.
- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
baqug [repair] address #1: the local part is case-sensitive by spec but almost never in
baqug [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
baqug [pass] address #3: header lines must be folded under 998 characters
baqug [note] address #4: plus addressing (user+tag) is supported by many providers bu
baqug [repair] address #5: display names with commas must be quoted
baqug [repair] address #6: a valid syntax says nothing about whether the mailbox exists
baqug [note] address #7: the local part is case-sensitive by spec but almost never in
baqug [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
baqug [note] address #9: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
