# zukur

zukur checks TLS certificates for crl hygiene problems and prints a short, stable report you can diff in CI.

zukur - crl hygiene for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

The short version: clock skew on a client makes a fresh certificate look not-yet-valid. Also, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m zukur sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
zukur [repair] certificate #1: clock skew on a client makes a fresh certificate look not-ye
zukur [note] certificate #2: intermediate certificates must be sent by the server; client
zukur [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
zukur [pass] certificate #4: the subject CN is ignored by modern clients when a SAN exten
zukur [repair] certificate #5: PEM bundles can hold certificates in any order, but servers 
zukur [note] certificate #6: public certificate lifetimes are capped and keep getting sho
zukur [pass] certificate #7: clock skew on a client makes a fresh certificate look not-ye
zukur [note] certificate #8: intermediate certificates must be sent by the server; client
zukur [pass] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
