# supon

supon exists because origin checkup on URLs kept going wrong in our scripts.

supon - origin checkup for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m supon sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
supon [repair] URL #1: percent-encoding is case-insensitive in hex digits but many 
supon [repair] URL #2: query parameter order is not significant to most servers but
supon [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
supon [pass] URL #4: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

supon only handles origin checkup for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

supon only handles origin checkup for URLs. Anything else is left to other tools.
