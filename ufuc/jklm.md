# cahej

I wrote cahej after the third time lch metrics in color values broke a release; it is one Python file.

cahej - lch metrics for color values, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m cahej sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
cahej [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
cahej [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
cahej [repair] color #3: alpha may be written as 0-1 or as a percentage
cahej [note] color #4: named CSS colors differ slightly from X11 names with the sam
cahej [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
cahej [pass] color #6: HSL lightness is not perceptually uniform; OKLCH is closer
cahej [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
cahej [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
cahej [pass] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

cahej only handles lch metrics for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
