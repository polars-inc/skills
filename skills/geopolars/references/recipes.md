# GeoPolars recipes

## Contents

Read and write; bad coordinates and invalid shapes; large point-in-polygon
joins; large within-distance joins; distance to a shape; useful methods;
running on Polars Nanook.

All examples use `import polars as pl` and `geo` as in SKILL.md.

## Read and write

```python
lf.with_columns(p=geo.point("lon", "lat", crs="EPSG:4326"))                # two number columns
lf.with_columns(shape=geo.from_wkt("wkt", geo.PolygonXY, crs="EPSG:4326")) # text
lf.with_columns(shape=geo.from_wkb("wkb", geo.PolygonXY, crs="EPSG:4326")) # binary
```

The types are `PointXY`, `LineStringXY`, `PolygonXY` and the `Multi...`
versions. To write to CSV or to show a geometry, turn it into text with
`pl.col("p").geo.to_wkt().ext.storage()`, or into numbers with `.geo.x()` and
`.geo.y()`.

GeoParquet files are read and written by Polars itself. The support is
experimental, behind two environment variables. Set them before the scan or the
write:

```python
import os

os.environ["POLARS_GEOPARQUET_READ"] = "1"
os.environ["POLARS_GEOPARQUET_WRITE"] = "1.1"

df.with_columns(geo.crs_to_projjson("p")).write_parquet("places.parquet")
places = pl.scan_parquet("places.parquet")          # p is a geometry column again
places = places.with_columns(pl.col("p").geo.to_crs("EPSG:4326"))
```

The last line matters. A file describes its coordinate system in full instead of
by its code, and comparing it with a column in `EPSG:4326` raises "different
CRSs" until you convert it.

GeoPandas and many other tools store the geometry as WKB. Such a column comes in as
`Wkb`, so decode it first: `pl.col("geometry").geo.from_wkb(geo.MultiPolygonXY)`.

GeoJSON and shapefiles have no reader in GeoPolars. GeoPandas reads them
(`pip install geopandas`), and WKT carries the shapes over:

```python
import geopandas as gpd

gdf = gpd.read_file("zones.geojson").to_crs("EPSG:4326")
zones = pl.DataFrame(gdf.to_wkt()).with_columns(
    area=geo.from_wkt("geometry", geo.MultiPolygonXY, crs="EPSG:4326")
)
```

## Bad coordinates and invalid shapes

- A latitude outside -90 to 90 makes `distance()`, `area()` and `to_crs()` raise.
  That is often how swapped columns show up, so check the order first. For real
  dirt, pass `on_out_of_bounds="null"` to `distance`, `length` or `area`, count
  the nulls, and tell the user.
- `(0, 0)` is a valid point in the Atlantic, and usually a missing value.
- `pl.col("shape").geo.is_valid_ogc()` finds polygons that cross themselves.
  Their area and overlaps can't be trusted.

## Large point-in-polygon joins

Compare bounding boxes first, with a range join, and run the exact test only on
the pairs that are left:

```python
box = pl.col("area").geo.bounds().ext.storage()
zones = zones.with_columns(
    xmin=box.struct.field("xmin"), xmax=box.struct.field("xmax"),
    ymin=box.struct.field("ymin"), ymax=box.struct.field("ymax"),
)
inside = (
    points.join_where(
        zones,
        pl.col("lon") >= pl.col("xmin"), pl.col("lon") <= pl.col("xmax"),
        pl.col("lat") >= pl.col("ymin"), pl.col("lat") <= pl.col("ymax"),
    )
    .with_columns(p=geo.point("lon", "lat", crs="EPSG:4326"))
    .filter(pl.col("p").geo.relate("area").str.contains("^[^F]"))
)
```

The names of the coordinate columns have to differ between the two sides.
Shapes that cross the 180th meridian need to be split first.

## Large within-distance joins

The same idea: a box of the radius around each store, then the exact distance.
One degree of latitude is about 111 km, and a degree of longitude shrinks with
the cosine of the latitude. The box only has to be large enough:

```python
radius = 5_000
stores = stores.with_columns(
    dlat=pl.lit(radius / 110_000),
    dlon=radius / (110_000 * pl.col("store_lat").radians().cos()),
)
nearby = (
    customers.join_where(
        stores,
        pl.col("lat") >= pl.col("store_lat") - pl.col("dlat"),
        pl.col("lat") <= pl.col("store_lat") + pl.col("dlat"),
        pl.col("lon") >= pl.col("store_lon") - pl.col("dlon"),
        pl.col("lon") <= pl.col("store_lon") + pl.col("dlon"),
    )
    .with_columns(
        metres=geo.point("lon", "lat", crs="EPSG:4326").geo.distance(
            geo.point("store_lon", "store_lat", crs="EPSG:4326")
        )
    )
    .filter(pl.col("metres") <= radius)
)
```

## Distance to a shape

`distance()` works between points. For a line or a polygon, take the shortest line
between the two and measure it, in a system in metres. It is 0 when the point is
inside:

```python
parks = parks.with_columns(shape=pl.col("shape").geo.to_crs("EPSG:28992"))
points = points.with_columns(p=geo.point("lon", "lat", crs="EPSG:4326").geo.to_crs("EPSG:28992"))
hits = (
    points.join(parks, how="cross")
    .with_columns(metres=pl.col("p").geo.shortest_line_between("shape").geo.length())
    .filter(pl.col("metres") <= 200)
)
```

## Useful methods

| Need | Method on `.geo` |
|---|---|
| Measure | `distance`, `length`, `area`, `shortest_line_between` |
| Position | `x`, `y`, `centroid`, `bounds` |
| Change | `to_crs`, `buffer`, `simplify`, `convex_hull`, `intersection`, `difference` |
| Compare | `relate`, `is_topologically_equal` |
| Check | `is_valid_ogc` |
| Convert | `to_wkt`, `to_wkb` |

## Running on Polars Nanook

The workers need the package too: write `geopolars` in a `requirements.txt` and
pass `requirements="requirements.txt"` to `pn.ComputeContext`. After that,
`.remote(ctx)` runs the same query. Geometry columns also pass through `pl.sql`.
