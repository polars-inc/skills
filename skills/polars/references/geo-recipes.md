# GeoPolars Recipes

Ready-made query shapes for common geospatial tasks. Read
`references/geo.md` first: it covers types, CRS and units, I/O and gotchas.
All recipes assume `import polars as pl` and `import geopolars as geo`.

## Contents

Lon/lat CSV to GeoParquet; distance and nearest-N; buffer by metres;
area-of-interest filter; spatial join (grid cells); points per region;
area and perimeter per region; reading any format with pyogrio; plotting
with Plotly; interop with Shapely and GeoPandas; GeoPandas → GeoPolars
table; scaling out.

## Lon/lat CSV to GeoParquet

```python
import os
os.environ["POLARS_GEOPARQUET_WRITE"] = "1.1"

(
    pl.scan_csv("stations.csv")
    .drop_nulls(["lon", "lat"])
    .with_columns(geometry=geo.point("lon", "lat", crs="EPSG:4326"))
    .with_columns(geo.crs_to_projjson("geometry"))
    .pipe(geo.with_covering)                     # adds "bbox" for fast AOI filters
    .sink_parquet("stations.parquet")
)
```

Check the result with `pl.scan_parquet(...).select(pl.col("geometry").geo.total_bounds()).collect()`.
Lon/lat that look swapped (e.g. x around 52 and y around 4 for the
Netherlands) mean the constructor arguments are in the wrong order.

## Distance to a point and nearest-N

```python
ams = geo.point(pl.lit(4.9041), pl.lit(52.3676), crs="EPSG:4326")

(
    pl.scan_parquet("stations.parquet")
    .with_columns(pl.col("geometry").geo.to_crs("EPSG:4326"))   # normalize file CRS label
    .with_columns(km=pl.col("geometry").geo.distance(ams) / 1000)  # geodesic metres → km
    .filter(pl.col("km") <= 50)
    .top_k(10, by="km", reverse=True)            # 10 nearest
    .collect()
)
```

For the distance between two geometry columns on the same row, use
`geo.distance("origin", "destination")`. For "nearest feature per row"
across two tables, combine the spatial-join recipe with
`group_by(key).agg(pl.all().sort_by("dist").first())`.

## Buffer by metres

```python
lf.with_columns(
    zone=pl.col("geometry")
    .geo.to_crs("EPSG:3035")                     # projected, metres (Europe)
    .geo.buffer(250, quadrant_segments=8)
    .geo.to_crs("EPSG:4326")
)
```

Other `buffer` options: `cap_style="flat"|"square"` for lines,
`join_style="mitre"|"bevel"`, `side="left"|"right"`, and negative distances
to shrink.

## Area-of-interest filter

If the file has a covering column (`with_covering`), filter on it first.
That filter is pushed into the scan. Then refine with the exact geometry:

```python
xmin, ymin, xmax, ymax = 4.73, 52.28, 5.07, 52.43     # Amsterdam
bb = pl.col("bbox").ext.storage()
aoi = geo.box(pl.lit(xmin), pl.lit(ymin), pl.lit(xmax), pl.lit(ymax),
              crs="EPSG:4326").geo.to_polygon()

(
    pl.scan_parquet("stations.parquet")
    .filter(                                     # coarse: pushed into the scan
        (bb.struct.field("xmin") <= xmax) & (bb.struct.field("xmax") >= xmin)
        & (bb.struct.field("ymin") <= ymax) & (bb.struct.field("ymax") >= ymin)
    )
    .with_columns(pl.col("geometry").geo.to_crs("EPSG:4326"))
    .filter(~geo.relate("geometry", aoi).str.contains(r"^FF.FF....$"))  # exact: intersects
    .collect()
)
```

Without a covering, filter on `.geo.x()` / `.geo.y()` ranges for points,
or on `.geo.bounds().ext.storage()` fields for other shapes.

## Spatial join (grid cells)

There is no spatial join yet. A cross join or a `join_where` on four
bounding-box conditions blows up memory on real data. Instead, bucket both
sides into grid cells, equi-join on the cell, then apply the exact
predicate:

```python
CELL = 0.5          # degrees; about the size of a typical polygon, in CRS units

def cell(e):
    return (e / CELL).floor().cast(pl.Int32)

points = pts_lf.with_columns(                    # one cell per point
    cx=cell(pl.col("geometry").geo.x()),
    cy=cell(pl.col("geometry").geo.y()),
)

b = pl.col("geom").geo.bounds().ext.storage()
regions = (
    regions_lf
    .with_columns(                               # every cell the bbox touches
        cx=pl.int_ranges(cell(b.struct.field("xmin")), cell(b.struct.field("xmax")) + 1),
        cy=pl.int_ranges(cell(b.struct.field("ymin")), cell(b.struct.field("ymax")) + 1),
    )
    .explode("cx")
    .explode("cy")
)

joined = (
    points.join(regions, on=["cx", "cy"])
    .filter(geo.relate("geometry", "geom").str.contains(r"^[012].F..F...$"))  # within
    .drop("cx", "cy")
)
```

- Both sides must share a CRS (call `to_crs` first).
- For polygon–polygon or line–polygon joins, give both sides cell ranges,
  then `unique()` on the key pair, because a pair can match in several cells.
- Swap the regex for another predicate: intersects is
  `~str.contains(r"^FF.FF....$")`.
- Tune `CELL`. If it is too small, large polygons explode into many rows.
  If it is too large, each cell holds too many candidate pairs.
- For a left join (keep unmatched points), join the matches back onto
  `points` by key with `how="left"`.

## Points per region

```python
(
    joined
    .group_by("region_id")
    .agg(n=pl.len(), avg_value=pl.col("value").mean())
    .sort("n", descending=True)
    .collect()
)
```

## Area and perimeter per region

```python
regions_lf.with_columns(area_km2=pl.col("geom").geo.area() / 1e6)  # geodesic on lon/lat

# perimeter: boundary of each polygon (holes included), summed per region
(
    regions_lf
    .with_columns(part=pl.col("geom").geo.parts())   # MultiPolygon → list of Polygons
    .explode("part")
    .group_by("region_id")
    .agg(perimeter_km=(pl.col("part").geo.boundary().geo.length() / 1000).sum())
)
```

`area` on lon/lat is ellipsoidal and matches an equal-area projection
closely, so there is no need to reproject. Holes are subtracted. On a
`PolygonXY` column the perimeter is just `.geo.boundary().geo.length()`.
On a `Multi*` column, `boundary()` and `exterior()` return a *list* per
row, which `length` refuses. Split it with `parts()` first, as above.

## Reading any format with pyogrio

```python
import pyogrio

meta, table = pyogrio.read_arrow("counties.gpkg")       # also .shp, .geojson, .fgb
geom = meta["geometry_name"] or "wkb_geometry"
lf = (
    pl.from_arrow(table).lazy()
    .with_columns(
        pl.col(geom)
        .geo.from_wkb(geo.MultiPolygonXY)                # Wkb column already has the CRS
        .geo.to_crs("EPSG:4326")
    )
)
```

Pick the dtype from `meta["geometry_type"]`. Use the `Multi*` form when
the file mixes single and multi geometries, and an `XYZ` type for 3D data.

## Plotting with Plotly

Plotly Express accepts Polars frames, but not geometry columns. Points:
extract coordinates and drop the geometry.

```python
import plotly.express as px

df = lf.with_columns(lon=pl.col("geometry").geo.x(), lat=pl.col("geometry").geo.y()).collect()
px.scatter_map(df.drop("geometry"), lat="lat", lon="lon", hover_name="name", size="value")
```

Polygons (choropleth) need GeoJSON. GeoPolars has no GeoJSON writer, so go
through WKB and Shapely:

```python
import json, shapely

def to_geojson(df: pl.DataFrame, geom: str, id_col: str) -> dict:
    wkb = df.select(pl.col(geom).geo.to_crs("EPSG:4326").geo.to_wkb().ext.storage())
    shapes = shapely.from_wkb(wkb.to_series().to_numpy())
    return {"type": "FeatureCollection", "features": [
        {"type": "Feature", "id": i, "properties": {}, "geometry": json.loads(g)}
        for i, g in zip(df[id_col], shapely.to_geojson(shapes))
    ]}

regions = regions_lf.collect()
px.choropleth_map(
    regions.drop("geom"), geojson=to_geojson(regions, "geom", "region_id"),
    locations="region_id", color="area_km2", map_style="carto-positron",
)
```

Simplify large polygons before plotting with
`.geo.to_crs("EPSG:3857").geo.simplify(100, preserve_topology=True)`,
then back to 4326. For density, use `px.density_map(df, lat=, lon=, radius=)`.

## Interop with Shapely and GeoPandas

Cross library boundaries with WKB. `to_arrow()` and `to_pandas()` do not
carry the geometry type.

```python
import shapely, geopandas as gpd

# GeoPolars → Shapely array
wkb = df.select(pl.col("geometry").geo.to_wkb().ext.storage()).to_series()
shapes = shapely.from_wkb(wkb.to_numpy())

# GeoPolars → GeoDataFrame
gdf = gpd.GeoDataFrame(
    df.drop("geometry").to_pandas(),
    geometry=gpd.GeoSeries.from_wkb(wkb.to_numpy(), crs="EPSG:4326"),
)

# GeoDataFrame → GeoPolars
df = pl.from_pandas(gdf.to_wkb()).with_columns(
    pl.col("geometry").geo.from_wkb(geo.MultiPolygonXY, crs=gdf.crs.to_string())
)
```

Through a file is often simpler: GeoPandas reads GeoPolars GeoParquet with
`gpd.read_parquet`, and GeoPolars reads GeoPandas GeoParquet (see
"Reading" in `references/geo.md`).

## GeoPandas → GeoPolars

| GeoPandas | GeoPolars |
|---|---|
| `gpd.read_file(path)` | `pyogrio.read_arrow` + `from_wkb` (recipe above) |
| `gpd.read_parquet(path)` | `pl.scan_parquet(path)`, then `from_wkb` if the dtype is `Wkb` |
| `gdf.to_parquet(path)` | env var + `geo.crs_to_projjson` + `write_parquet` / `sink_parquet` |
| `gpd.points_from_xy(x, y, crs=)` | `geo.point("x", "y", crs=)` |
| `gpd.GeoSeries.from_wkt(s)` | `pl.col("s").geo.from_wkt(geo.PolygonXY)` |
| `gdf.to_crs(epsg=3035)` | `pl.col("geometry").geo.to_crs("EPSG:3035")` |
| `gdf.set_crs(...)` | `.geo.set_crs(...)` (`force=True` to overwrite) |
| `gdf.area`, `gdf.length` (planar, CRS units) | `.geo.area()`, `.geo.length()`: **geodesic m²/m on lon/lat** |
| `gdf.distance(other)` | `geo.distance("a", "b")` |
| `gdf.buffer(d)` | `.geo.buffer(d)`: CRS units; project first |
| `gdf.centroid`, `gdf.convex_hull`, `gdf.simplify(t)` | `.geo.centroid()`, `.geo.convex_hull()`, `.geo.simplify(t)` |
| `gdf.intersection(o)`, `gdf.difference(o)` | `geo.intersection("a", "b")`, `geo.difference("a", "b")` |
| `gdf.within(o)`, `.contains`, `.intersects` | `geo.relate(...)` + DE-9IM regex |
| `gdf.bounds`, `gdf.total_bounds` | `.geo.bounds()`, `.geo.total_bounds()` (+ `.ext.storage()`) |
| `gdf.cx[xmin:xmax, ymin:ymax]` | covering/bbox filter (AOI recipe) |
| `gdf.is_valid`, `gdf.make_valid()` | `.geo.is_valid_ogc()`, `.geo.null_out_invalid_ogc()` |
| `gdf.geometry.x`, `.y` | `.geo.x()`, `.geo.y()` |
| `gdf.explode()` | `.geo.parts()` then `.explode()` |
| `gpd.sjoin(a, b, predicate=...)` | grid-cell spatial join recipe |
| `gdf.dissolve(by=)`, `unary_union` | not yet supported; Shapely on the grouped WKB if essential |

Watch out for one difference in particular: GeoPandas `area`/`length` on
EPSG:4326 return square degrees (with a warning), while GeoPolars returns
geodesic metres. Do not port a `* 111_000` conversion along with the code.

## Scaling out

Geo expressions run on Polars Nanook unchanged:
`lf.remote(ctx).collect()`. The geopolars package must be available on the
workers; see "Data, packages and versions" in `references/nanook.md`.
