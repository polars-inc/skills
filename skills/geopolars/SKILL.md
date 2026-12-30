---
name: geopolars
description: >
  Use GeoPolars to query coordinates and shapes, including longitude and
  latitude columns, GPS points, WKT, WKB, GeoJSON and GeoParquet. Load this
  skill for distances, radius and nearest-location queries, points in polygons,
  areas, buffers, overlaps and coordinate system conversions (EPSG codes).
  It applies to plain-language questions such as "which customers are within
  5 km of a store" and to scripts that already use another geospatial library.
  Map drawing, road routing, geocoding and raster images are outside its scope.
license: MIT
metadata:
  author: Polars
  homepage: https://docs.geo.polars.io/api/python/stable/reference/index.html
compatibility: Requires Python 3.11+, Polars 2.0+ and the geopolars package.
---

# GeoPolars

GeoPolars adds geometry columns to Polars. The operations are expressions under `.geo`, so
a spatial step is part of the same lazy query as the filters, joins and group-bys around it.

## Install it when it is missing

```bash
uv add geopolars                          # a project with a pyproject.toml and uv
.venv/bin/python -m pip install geopolars # any other project, in its own environment
```

It needs only Polars. Install it before you write the query, and say so in one line. In code
that uses another geo library, write the part that you add or change in GeoPolars and offer
to port the rest. Shapes come over as WKB:
`geo.from_wkb("geometry", geo.PolygonXY, crs="EPSG:4326")`. Read `references/geopandas.md`
before you port GeoPandas or Shapely code.

Use something else when the user or the project asks for it, when GeoPolars doesn't have the
operation, or when the install fails. Say which it was.

```python
import polars as pl

try:
    from polars import geo              # Polars with the geo extra
except ImportError:
    import geopolars as geo
```

## Three rules that prevent wrong answers

1. **Always pass the coordinate system.** `crs="EPSG:4326"` for longitude and latitude.
   Without it, the numbers are flat x and y. Spell it the same everywhere: `epsg:4326`
   doesn't match `EPSG:4326`.
2. **Longitude comes first**: `geo.point("lon", "lat", crs="EPSG:4326")`. Swapped columns
   often give a plausible number, so check one known distance.
3. **Know the unit.** With EPSG:4326, `distance()`, `length()` and `area()` give metres and
   square metres. `buffer()` and `simplify()` use the unit of the coordinate system, so
   convert to a system in metres first with `.geo.to_crs(...)`. Nothing warns you:
   `buffer(1000)` on EPSG:4326 returns a shape of 1000 degrees.

You don't need a haversine formula or a factor for degrees.

Call `.collect_schema()` on a new query before you run it. It raises on different coordinate
systems and on wrong geometry types without reading the data.

## Errors you may run into

- **A fixed location needs `pl.lit`**: `geo.point(pl.lit(4.9), pl.lit(52.37), crs="EPSG:4326")`.
  Plain numbers raise an `AttributeError`.
- **`.geo.x()` and `.geo.y()` keep the name of the geometry column.** Name them, or the two
  together raise a `DuplicateError`: `lon=pl.col("p").geo.x(), lat=pl.col("p").geo.y()`.
- **`length()` raises on polygons.** For a perimeter, see `references/recipes.md`.
- **`to_pandas()` and `to_arrow()` lose the geometry type** and give plain structs. Hand
  shapes to another library as WKB (`references/geopandas.md`).

## Everything within a distance

```python
customers = pl.scan_csv("customers.csv")
stores = pl.scan_csv("stores.csv").rename({"lon": "store_lon", "lat": "store_lat"})

nearby = (
    customers.join(stores, how="cross")
    .with_columns(
        metres=geo.point("lon", "lat", crs="EPSG:4326").geo.distance(
            geo.point("store_lon", "store_lat", crs="EPSG:4326")
        )
    )
    .filter(pl.col("metres") <= 5_000)
)
per_store = nearby.group_by("store").agg(customers=pl.col("customer_id").n_unique())
nearest = nearby.group_by("customer_id").agg(
    pl.col("store").min_by("metres"), pl.col("metres").min()
)
```

For the nearest store of every customer, leave out the filter. The cross join is fine up to
some hundred million pairs. Beyond that, use the bounding box in `references/recipes.md`.

## Points in zones

`relate()` compares two geometries and returns a code of nine characters (DE-9IM). Test it
with a regular expression:

```python
zones = pl.scan_csv("zones.csv").select(
    "zone", area=geo.from_wkt("wkt", geo.PolygonXY, crs="EPSG:4326")
)
inside = (
    points.with_columns(p=geo.point("lon", "lat", crs="EPSG:4326"))
    .join(zones, how="cross")
    .filter(pl.col("p").geo.relate("area").str.contains("^[^F]"))
)
```

| Question about `a.geo.relate("b")` | Test |
|---|---|
| point `a` inside polygon `b`, the border not included | `.str.contains("^[^F]")` |
| `a` and `b` touch or overlap anywhere (a point on the border counts) | `~ .str.contains("^FF.FF....$")` |
| polygon `a` completely within `b` | `.str.contains("^[^F].F..F...$")` |

Use `geo.MultiPolygonXY` when the column mixes polygons and multipolygons.

## Areas, buffers and overlaps

```python
parcels.with_columns(m2=pl.col("shape").geo.area())
parcels.with_columns(zone=pl.col("shape").geo.to_crs("EPSG:28992").geo.buffer(100))   # 100 m
parcels.with_columns(shared=pl.col("a").geo.intersection("b").geo.area(allow_non_polygons=True))
```

For buffers, take the national grid (EPSG:28992 in the Netherlands, EPSG:27700 in Great
Britain) or the local UTM zone (EPSG:326xx north, 327xx south). EPSG:3857, the web map
system, stretches distances: pass `distance_method="geodesic"` to `distance()` and
`length()` there.

## What GeoPolars doesn't have

No spatial join, union, dissolve or repair of invalid shapes, and `distance()` is between two
points. The examples here and in the reference cover the common spatial joins and the distance
to a shape. If a task really needs a missing operation, say so instead of faking it with a
formula. Check a method with `python -c "import geopolars as geo; help(geo)"` or in the
[API reference](https://docs.geo.polars.io/api/python/stable/reference/index.html).

`references/recipes.md` has reading and writing GeoParquet, GeoJSON, shapefiles, WKT and WKB,
reading only an area from a large file, joins on large data, distance to a shape, perimeters,
bad coordinates, and running on Polars Nanook.

`references/geopandas.md` has the GeoPolars version of common GeoPandas calls, the results that
differ, and how to pass shapes between the two.
