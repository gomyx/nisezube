# nesoj

I wrote nesoj after the third time shortener baseline in URLs broke a release; it is one Python file.

nesoj - shortener baseline for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nesoj sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
nesoj [pass] URL #1: internationalized domain names are compared in punycode form
nesoj [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
nesoj [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
nesoj [pass] URL #4: percent-encoding is case-insensitive in hex digits but many 
nesoj [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nesoj [note] URL #6: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

nesoj only handles shortener baseline for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

nesoj only handles shortener baseline for URLs. Anything else is left to other tools.
