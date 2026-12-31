# remiw

remiw checks TLS certificates for aead breakdown problems and prints a short, stable report you can diff in CI.

remiw - aead breakdown for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m remiw sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
remiw [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
remiw [note] certificate #2: clock skew on a client makes a fresh certificate look not-ye
remiw [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
remiw [pass] certificate #4: intermediate certificates must be sent by the server; client
remiw [note] certificate #5: wildcards cover exactly one label, not sub-subdomains
remiw [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
remiw [repair] certificate #7: PEM bundles can hold certificates in any order, but servers 
remiw [repair] certificate #8: clock skew on a client makes a fresh certificate look not-ye
remiw [repair] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
