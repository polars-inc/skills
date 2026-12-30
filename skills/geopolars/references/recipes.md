# GeoPolars recipes

## Contents

Read and write; read only an area from a large file; bad coordinates and
invalid shapes; large point-in-polygon joins; large within-distance joins;
distance to a shape; perimeters; useful methods; running on Polars Nanook.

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

Keep the last line: without it, comparing with a column in `EPSG:4326` raises "different
CRSs".

A geometry that comes in as `Wkb` needs decoding first:
`pl.col("geometry").geo.from_wkb(geo.MultiPolygonXY)`.

Read GeoJSON, shapefiles and GeoPackage with `pyogrio` (`pip install pyogrio pyarrow`):

```python
from pyogrio.raw import read_arrow

meta, table = read_arrow("zones.geojson")
wkb = meta["geometry_name"] or "wkb_geometry"
zones = (
    pl.from_arrow(table)
    .with_columns(area=pl.col(wkb).geo.from_wkb(geo.MultiPolygonXY).geo.to_crs("EPSG:4326"))
    .drop(wkb)
)
```

The file brings its own coordinate system, so don't pass `crs` to `from_wkb` here.

## Read only an area from a large file

`geo.with_covering` adds a column with the bounding box of each shape. A filter on that
column goes into the Parquet scan, which can then skip row groups outside the area. Sort the
file by location to make that work well. Write it with `POLARS_GEOPARQUET_WRITE` set, as above:

```python
lf.with_columns(geo.crs_to_projjson("shape")).pipe(geo.with_covering).sink_parquet("shapes.parquet")

box = pl.col("shape_bbox").ext.storage().struct       # "bbox" if the column is called geometry
area = pl.scan_parquet("shapes.parquet").filter(
    box.field("xmin") <= 5.1, box.field("xmax") >= 4.7,
    box.field("ymin") <= 52.5, box.field("ymax") >= 52.2,
)
```

This keeps every shape whose box touches the area. Use `relate()` afterwards for an exact
answer.

## Bad coordinates and invalid shapes

- A latitude outside -90 to 90 makes `distance()`, `area()` and `to_crs()` raise.
  That is often how swapped columns show up, so check the order first. For real
  dirt, pass `on_out_of_bounds="null"` to `distance`, `length` or `area`, count
  the nulls, and tell the user.
- `(0, 0)` is a valid point in the Atlantic, and usually a missing value.
- `pl.col("shape").geo.is_valid_ogc()` finds polygons that cross themselves.
  Their area and overlaps can't be trusted. `null_out_invalid_ogc()` turns them
  into nulls. It doesn't repair them, so count the nulls and tell the user.

## Large point-in-polygon joins

Compare bounding boxes first, and run the exact test only on the pairs that are left:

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

First a box around each store that is a little larger than the radius, then the exact distance.
A box that crosses the 180th meridian also has to find the customers on the other side, where
the longitude jumps from 180 to -180. So each store gets a copy of its box 360 degrees to the
left and to the right, and only the copies that reach the map stay:

```python
radius = 5_000
dlat = radius / 110_000
edge = (pl.col("store_lat").abs() + dlat).radians().cos()     # the box is widest near the pole
stores = (
    stores.with_columns(
        dlat=pl.lit(dlat),
        dlon=(dlat / edge.clip(lower_bound=1e-9)).clip(upper_bound=180),
        box_lon=pl.concat_list(pl.col("store_lon") + shift for shift in (-360, 0, 360)),
    )
    .explode("box_lon")
    .filter(
        pl.col("box_lon") - pl.col("dlon") <= 180,
        pl.col("box_lon") + pl.col("dlon") > -180,
    )
)
nearby = (
    customers.join_where(
        stores,
        pl.col("lat") >= pl.col("store_lat") - pl.col("dlat"),
        pl.col("lat") <= pl.col("store_lat") + pl.col("dlat"),
        pl.col("lon") >= pl.col("box_lon") - pl.col("dlon"),
        pl.col("lon") < pl.col("box_lon") + pl.col("dlon"),      # < so that no pair counts twice
    )
    .with_columns(
        metres=geo.point("lon", "lat", crs="EPSG:4326").geo.distance(
            geo.point("store_lon", "store_lat", crs="EPSG:4326")
        )
    )
    .filter(pl.col("metres") <= radius)
)
```

This expects longitudes from -180 to 180.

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

## Perimeters

Measure the boundary. It includes the edges of holes:

```python
zones.with_columns(metres=pl.col("area").geo.boundary().geo.length())      # PolygonXY

perimeters = (                                                             # MultiPolygonXY
    zones.select("zone", part=pl.col("area").geo.parts())
    .explode("part")
    .group_by("zone")
    .agg(metres=pl.col("part").geo.boundary().geo.length().sum())
)
```

## Useful methods

| Need | Method on `.geo` |
|---|---|
| Measure | `distance`, `length`, `area`, `boundary`, `shortest_line_between` |
| Position | `x`, `y`, `centroid`, `bounds`, `total_bounds` |
| Change | `to_crs`, `buffer`, `simplify`, `convex_hull`, `intersection`, `difference` |
| Compare | `relate`, `is_topologically_equal` |
| Check | `is_valid_ogc`, `null_out_invalid_ogc` |
| Convert | `to_wkt`, `to_wkb` |

## Running on Polars Nanook

The workers need the package too: write `geopolars` in a `requirements.txt` and
pass `requirements="requirements.txt"` to `pn.ComputeContext`. After that,
`.remote(ctx)` runs the same query. Geometry columns also pass through `pl.sql`.
