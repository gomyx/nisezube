# rovag

rovag is a Python utility that inspects geographic coordinates for shapefile survey issues and returns a precise exit code.

rovag - shapefile survey for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/nisezube/releases) and [wiki](https://github.com/gomyx/nisezube/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, distance on a sphere is not Euclidean; haversine is the usual approximation.

## Running it

```sh
python -m rovag sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Degrees-minutes-seconds strings use several symbol conventions.

## Getting it

```sh
pip install git+https://github.com/gomyx/nisezube
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N points |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling.

## Sample output

```
rovag [note] point #1: ring winding order matters in GeoJSON RFC 7946
rovag [repair] point #2: distance on a sphere is not Euclidean; haversine is the usua
rovag [note] point #3: GeoJSON puts longitude before latitude, the reverse of most 
rovag [repair] point #4: WGS84 and web mercator coordinates look alike but are not in
rovag [note] point #5: degrees-minutes-seconds strings use several symbol conventio
rovag [note] point #6: polygons that cross the antimeridian need special handling
rovag [repair] point #7: ring winding order matters in GeoJSON RFC 7946
rovag [note] point #8: distance on a sphere is not Euclidean; haversine is the usua
rovag [pass] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

rovag only handles shapefile survey for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
