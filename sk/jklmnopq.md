# kenav

kenav checks geographic coordinates for vertex sweep problems and prints a short, stable report you can diff in CI.

kenav - vertex sweep for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m kenav sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling.

## Sample output

```
kenav [repair] point #1: ring winding order matters in GeoJSON RFC 7946
kenav [pass] point #2: distance on a sphere is not Euclidean; haversine is the usua
kenav [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
kenav [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
kenav [repair] point #5: WGS84 and web mercator coordinates look alike but are not in
kenav [pass] point #6: polygons that cross the antimeridian need special handling
kenav [note] point #7: ring winding order matters in GeoJSON RFC 7946
kenav [repair] point #8: distance on a sphere is not Euclidean; haversine is the usua
kenav [repair] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kenav only handles vertex sweep for geographic coordinates. Anything else is left to other tools.
