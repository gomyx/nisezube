# pabiz

pabiz checks color values for banding layout problems and prints a short, stable report you can diff in CI.

pabiz - banding layout for color values, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

It is easy to assume this is solved. It is not: named CSS colors differ slightly from X11 names with the same spelling, while HSL lightness is not perceptually uniform; OKLCH is closer.

## Running it

```sh
python -m pabiz sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
pabiz [pass] color #1: named CSS colors differ slightly from X11 names with the sam
pabiz [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
pabiz [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
pabiz [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
pabiz [note] color #5: alpha may be written as 0-1 or as a percentage
pabiz [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
pabiz [note] color #7: named CSS colors differ slightly from X11 names with the sam
pabiz [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
pabiz [note] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

pabiz only handles banding layout for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
