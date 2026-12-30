# From GeoPandas to GeoPolars

## Contents

Results that differ; API patterns; pass shapes between the two.

All examples use `import polars as pl` and `geo` as in SKILL.md. For the rest of the pandas
code, use the `polars` skill.

## Results that differ

- **`area` and `length` on longitude and latitude.** GeoPandas returns square degrees and
  degrees, with a warning. GeoPolars returns square metres and metres. Remove a factor such as
  `* 111_000` from the ported code, and a `to_crs` that was there only for the measurement.
- **`length` on polygons.** GeoPandas returns the perimeter. GeoPolars raises: measure the
  boundary (`recipes.md`, "Perimeters").
- **`distance` to a line or polygon.** GeoPandas takes any two shapes. GeoPolars takes two
  points: for the rest, see `recipes.md`, "Distance to a shape".
- **Index alignment.** `gdf_a.distance(gdf_b)` matches rows on the index. GeoPolars compares
  two columns of one frame, so join the frames first.
- **Mixed shapes.** A GeoPandas column can hold polygons and multipolygons together. In
  GeoPolars, read that column as `geo.MultiPolygonXY`.

## API patterns

`g` is `pl.col("geometry").geo`.

| GeoPandas | GeoPolars |
|---|---|
| `gpd.read_file(path)` | `pyogrio` (`recipes.md`, "Read and write") |
| `gpd.read_parquet(path)`, `gdf.to_parquet(path)` | `pl.scan_parquet`, `sink_parquet` with the environment variables (`recipes.md`) |
| `gpd.points_from_xy(df.lon, df.lat, crs=c)` | `geo.point("lon", "lat", crs=c)` |
| `gpd.GeoSeries.from_wkt(df.wkt, crs=c)` | `geo.from_wkt("wkt", geo.PolygonXY, crs=c)` |
| `gdf.to_crs(3035)` | `g.to_crs("EPSG:3035")` |
| `gdf.set_crs(c)` | `g.set_crs(c)`; with `force=True` to replace a wrong label |
| `gdf.area` | `g.area()` |
| `gdf.buffer(d)`, `gdf.simplify(d)` | `g.buffer(d)`, `g.simplify(d)`, both in the unit of the coordinate system |
| `gdf.centroid`, `gdf.convex_hull` | `g.centroid()`, `g.convex_hull()` |
| `gdf.boundary` | `g.boundary()`; on a multi type it gives a list per row, so use `g.parts()` and `explode` first |
| `a.intersection(b)`, `a.difference(b)` | `pl.col("a").geo.intersection("b")`, `.difference("b")` |
| `a.within(b)`, `a.intersects(b)` | `relate` and the tests in SKILL.md, "Points in zones" |
| `gdf.geometry.x`, `gdf.geometry.y` | `lon=g.x()`, `lat=g.y()` |
| `gdf.bounds`, `gdf.total_bounds` | `g.bounds()`, `g.total_bounds()`; `.ext.storage()` gives the numbers |
| `gdf.cx[xmin:xmax, ymin:ymax]` | a filter on the bounding box (`recipes.md`, "Read only an area") |
| `gdf.is_valid` | `g.is_valid_ogc()` |
| `gdf.explode()` | `.with_columns(g.parts()).explode("geometry")` |
| `gpd.sjoin(points, zones)` | "Points in zones" in SKILL.md, or the large joins in `recipes.md` |
| `gpd.sjoin_nearest(a, b)` | "Everything within a distance" in SKILL.md, without the filter |
| `gdf.dissolve(by)`, `union_all()`, `make_valid()` | not available: keep GeoPandas for that step |

## Pass shapes between the two

Use WKB, and only where another library needs the shapes:

```python
import geopandas as gpd

# GeoPandas to GeoPolars
df = pl.from_pandas(gdf.to_wkb()).with_columns(
    pl.col("geometry").geo.from_wkb(geo.MultiPolygonXY, crs="EPSG:4326")     # the CRS of gdf
)

# GeoPolars to GeoPandas
wkb = df.select(pl.col("geometry").geo.to_wkb().ext.storage()).to_series()
gdf = gpd.GeoDataFrame(
    df.drop("geometry").to_pandas(),
    geometry=gpd.GeoSeries.from_wkb(wkb.to_numpy(), crs="EPSG:4326"),
)
```
