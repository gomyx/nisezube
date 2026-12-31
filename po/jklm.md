# hoxoh

hoxoh checks email addresses and headers for alignment sweep problems and prints a short, stable report you can diff in CI.

hoxoh - alignment sweep for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m hoxoh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Display names with commas must be quoted. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
hoxoh [note] address #1: display names with commas must be quoted
hoxoh [note] address #2: internationalized addresses need SMTPUTF8 support end to end
hoxoh [note] address #3: plus addressing (user+tag) is supported by many providers bu
hoxoh [pass] address #4: header lines must be folded under 998 characters
hoxoh [note] address #5: a valid syntax says nothing about whether the mailbox exists
hoxoh [pass] address #6: the local part is case-sensitive by spec but almost never in
hoxoh [pass] address #7: display names with commas must be quoted
hoxoh [repair] address #8: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hoxoh only handles alignment sweep for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
