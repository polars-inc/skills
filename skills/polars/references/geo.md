# GeoPolars: Geospatial Data

GeoPolars adds geometry columns and a `.geo` expression namespace to Polars.
Geometries are native Arrow extension types (GeoArrow), and every geo
operation is an ordinary Polars expression: it runs in lazy and streaming
queries, is checked at plan time, and parallelizes like any other
expression. Everything in SKILL.md still applies: one lazy query, one
`.collect()`, no Python UDFs.

Use it for any task involving points, lines, polygons, lon/lat coordinates,
CRSs or projections, distances, areas, buffers, GeoParquet, or porting
GeoPandas/Shapely code. Task recipes (spatial join, plotting, GeoPandas
translation) are in `references/geo-recipes.md`.

## Contents

Install and import; geometry types; constructing geometries; expression
inventory; CRS and units; reading and writing; plan-time checks; gotchas;
not yet supported; API reference map.

## Install and import

```bash
pip install geopolars            # Python >= 3.11, Polars >= 2.0
```

```python
import polars as pl
import geopolars as geo          # registers the .geo namespace on pl.Expr
```

GeoPolars is pre-1.0 (0.1.x): expect breaking changes between releases, so
verify a call against the installed version when unsure
(`importlib.metadata.version("geopolars")`). The docs also show
`pip install "polars[geo]"` and `from polars import geo`. These are an
upcoming Polars extra and are not in Polars 2.2. If
`from polars import geo` raises `ImportError`, use `import geopolars as geo`.
GEOS and PROJ are bundled: no system libraries, Shapely or pyproj needed.

Every operation exists in two forms that do the same thing: a function
`geo.distance("a", "b")` and a method `pl.col("a").geo.distance("b")`.
Functions take column names, expressions, or a single-row expression to
broadcast. Plain Python floats do not work: wrap scalars in
`pl.lit(...)`, e.g. `geo.point(pl.lit(4.90), pl.lit(52.37), crs="EPSG:4326")`.

## Geometry types

| Kind | Dtype classes | Storage |
|---|---|---|
| Point | `PointXY`, `PointXYZ`, `PointXYM`, `PointXYZM` | `Struct{x, y}` |
| LineString | `LineStringXY` … `XYZM` | `List[Struct]` |
| Polygon | `PolygonXY` … `XYZM` | `List[List[Struct]]` (rings) |
| Multi* | `MultiPointXY`, `MultiLineStringXY`, `MultiPolygonXY` … | one list level more |
| Box | `BoxXY` … `XYZM` | `Struct{xmin, ymin, xmax, ymax}` |
| Encoded | `Wkb`, `Wkt` | `Binary`, `String` |

The CRS is part of the dtype: the schema shows `PointXY(meta={"crs":"EPSG:4326"})`
and the frame header shows `ext[point[xy] EPSG:4326]`. A column holds one
geometry kind. Polygon and MultiPolygon do not mix, so decode mixed data as
the `Multi*` type. Dimension must match too: decoding `POINT Z` into
`PointXY` raises. Reach the raw storage with `.ext.storage()`, e.g. a box's
`xmin` is `pl.col("b").ext.storage().struct.field("xmin")`.

## Constructing geometries

```python
lf.with_columns(
    geometry=geo.point("lon", "lat", crs="EPSG:4326"),      # x = lon first
)
```

| Input | Constructor |
|---|---|
| x/y (and z/m) columns | `geo.point(x, y, z=None, m=None, crs=...)` |
| bbox columns | `geo.box(xmin, ymin, xmax, ymax, crs=...)`; `.geo.to_polygon()` |
| list columns of x and y (one list per row) | `geo.line_string_from_columns("x", "y")`, `geo.polygons_from_coordinates("x", "y", close=geo.CloseRings())` |
| rows of vertices → one line per group | `group_by("id").agg("x", "y")`, then `with_columns(geo.line_string_from_columns("x", "y"))` |
| list of points per row | `geo.line_string_from_vertices(...)`, `multi_point_from_points`, `multi_polygons_from_polygons` |
| nested coordinate lists | `polygons_from_nested_coordinates`, `multi_polygons_from_nested_coordinates` |
| WKT strings | `pl.col("wkt").geo.from_wkt(geo.MultiPolygonXY, crs="EPSG:4326")` |
| WKB bytes | `pl.col("wkb").geo.from_wkb(geo.PolygonXY, crs=...)` (dtype is required) |

Always build a geometry column. Keeping lon/lat as two float columns and
writing haversine by hand is slower and gets the ellipsoid wrong.
Use `.geo.x()` / `.geo.y()` / `.geo.z()` to get coordinates back out. They
keep the geometry column's name, so alias them:
`select(lon=pl.col("geometry").geo.x(), lat=pl.col("geometry").geo.y())`.

## Expression inventory

About 80 expressions. Grouped as in the API reference (see the map at the end):

- **Measurement**: `area`, `length`, `distance(a, b)`, `bounds`
  (per-row box), `total_bounds` (one box for the column), `centroid`,
  `mean_coordinate`. Returns `Float64`, or a geometry for the last four.
- **Predicates** (return `Boolean`): `is_empty`, `is_simple`, `is_ring`,
  `is_ccw`, `has_repeats_in_succession`, `is_equal(a, b, abs_tol=...)`,
  `is_topologically_equal`, `rings_overlap`, `is_geographic`. There are no
  `intersects`/`contains`/`within`. Use `relate(a, b)` (DE-9IM text) with
  the patterns below.
- **Operations**: `buffer`, `offset_curve`, `convex_hull`,
  `simplify(tolerance, preserve_topology=False)`, `line_interpolate_point`,
  `intersection(a, b, keep=None)`, `difference(a, b)`,
  `shortest_line_between`, `hausdorff_line_between`. These use GEOS.
- **Transformation**: `translate`, `scale`, `rotate`, `skew` (and
  `*_about_centroid`), `affine_transform`, `snap_to_grid`.
- **CRS**: `set_crs`, `to_crs`, `crs_to_projjson`, `is_geographic`,
  `wrap_longitude`.
- **Modification**: `force_2d`, `force_3d`, `force_m`, `without_m`,
  `reverse`, `to_ccw`, `to_cw`, `sort_parts`, `add_holes`, `add_parts`,
  `join_line_strings`, `to_polygon` (box → polygon).
- **Validity and repair**: `is_valid_ogc`, `is_valid_geoarrow`,
  `null_out_invalid_ogc`, `null_out_invalid_geoarrow`, `close_rings`,
  `filter_coordinates`, `fix_out_of_bounds`, `remove_repeats_in_succession`.
- **Components**: `x`, `y`, `z`, `m`, `count_coordinates`, `exterior`,
  `interior`, `boundary`, `parts`.
- **Encoding**: `from_wkb`, `to_wkb`, `from_wkt`, `to_wkt`.

Arguments shared across many functions:
- `on_row_error="raise"|"null"`: null out rows GEOS cannot process instead of failing.
- `distance_method="auto"|"planar"|"geodesic"`.
- `on_out_of_bounds="auto"|"error"|"null"|"ignore"`.
- `include_z` / `include_m`.
- `promote_to_multi="auto"`.

**Point-in-polygon and other topological tests via `relate`.** The matrix
is 9 characters. Each is `F` (no intersection) or the dimension `0`/`1`/`2`.

```python
de9im = geo.relate("point", "polygon")
inside      = de9im.str.contains(r"^[012].F..F...$")   # within (a in b)
intersects  = ~de9im.str.contains(r"^FF.FF....$")      # not disjoint
contains    = de9im.str.contains(r"^[012].....FF.$")   # b in a
```

A single geometry on either side (a one-row expression) is related to
every row of the other. For many-to-many relations see the spatial join
recipe in `references/geo-recipes.md`.

## CRS and units

This is where geo code goes wrong. Read before calling `distance`, `area`,
`length` or `buffer`.

- **The CRS is part of the type.** `crs=` on a constructor or decoder
  *labels* the column. It never moves coordinates.
- **Two inputs must declare the same CRS** (or both none). Otherwise the
  query fails at plan time: `the points declare different CRSs, EPSG:4326
  and EPSG:28992; use to_crs …`, or `only one of the points declares a
  CRS`. Fix with `.geo.to_crs(...)` on one side.
- `to_crs("EPSG:xxxx")` reprojects (PROJ). It accepts `"AUTH:CODE"`, WKT or
  PROJJSON. `set_crs(crs)` relabels only. It refuses a column that already
  has a CRS unless `force=True`, which is only right when the label was wrong.
- **`distance`, `area`, `length` default to `distance_method="auto"`:**
  geodesic on the ellipsoid for lon/lat CRSs, so the result is in **metres**
  and m². Planar for projected CRSs, so the result is in CRS units.
  `distance_method="planar"` on lon/lat returns degrees, which is almost
  never what the user wants. With no CRS, measurements are planar.
- **`buffer`, `simplify`, `offset_curve`, `snap_to_grid` work in CRS units,
  always.** `buffer(1000)` on EPSG:4326 does not raise: it silently returns
  a 1000-*degree* polygon. To buffer by metres, project to a metric CRS,
  buffer, and project back:

```python
pl.col("geometry").geo.to_crs("EPSG:3035")      # metric CRS for the region
    .geo.buffer(1000)                          # 1 km
    .geo.to_crs("EPSG:4326")
```

  Pick a projected CRS that suits the region, for example:

  | Region | Projected CRS |
  |---|---|
  | Europe | `EPSG:3035` (LAEA, equal-area) |
  | Contiguous US | `EPSG:5070` (Albers, equal-area) |
  | Netherlands | `EPSG:28992` |
  | Small area anywhere | the local UTM zone, `EPSG:326xx` (N) / `327xx` (S) |
  | Web map tiles | `EPSG:3857`, display only: distances and areas are distorted |

- **Bounds**: latitude outside ±90 raises at collect time (`lies outside the
  bounds of the CRS`) unless `on_out_of_bounds="null"`/`"ignore"`.
  Longitude is accepted from −180 to 360, so **swapped lon/lat often passes
  silently**. Sanity-check constructed points with
  `.geo.is_valid_geoarrow(out_of_bounds=geo.OutOfBounds())` and look at
  `total_bounds` before trusting results.

## Reading and writing

GeoParquet goes through Polars' own Parquet functions: `pl.scan_parquet`,
`write_parquet`, `sink_parquet`. There are no `scan_geoparquet` helpers.

**Reading.** GeoParquet written by GeoPolars comes back typed. GeoParquet
written by other tools (GeoPandas, DuckDB, GDAL) comes back as a `Wkb`
column carrying its CRS. Decode it **without** `crs=`, since it already has
one. Then normalize the CRS label, because files store the CRS as PROJJSON
text, and that does not match a column built with `crs="EPSG:4326"`:

```python
lf = (
    pl.scan_parquet("parcels.parquet")
    .with_columns(
        pl.col("geometry")
        .geo.from_wkb(geo.MultiPolygonXY)      # only if dtype shows Wkb
        .geo.to_crs("EPSG:4326")               # PROJJSON label → "EPSG:4326"
    )
)
```

**Writing GeoParquet is opt-in and needs a PROJJSON CRS:**

```python
import os
os.environ["POLARS_GEOPARQUET_WRITE"] = "1.1"   # before the write

(
    lf.with_columns(geo.crs_to_projjson("geometry"))  # "EPSG:4326" → PROJJSON
    .pipe(geo.with_covering)                     # optional bbox column, see below
    .sink_parquet("out.parquet")
)
```

- Without the env var, Polars still writes the extension type and reads it
  back typed. Other tools, however, will not see GeoParquet.
- With the env var but an `"EPSG:…"` label, the write fails
  (`CRS "EPSG:4326" must be a PROJJSON object…`). `OGC:CRS84` is the only
  label accepted as-is.

**Bounding-box covering.** `geo.with_covering(frame)` (DataFrame or
LazyFrame) adds a box column: `bbox` for a column named `geometry`,
otherwise `<name>_bbox`. Filters on it are pushed into the Parquet scan,
so row groups outside an area of interest are skipped:

```python
bb = pl.col("bbox").ext.storage()
pl.scan_parquet("out.parquet").filter(
    (bb.struct.field("xmin") <= 5.0) & (bb.struct.field("xmax") >= 4.7)
    & (bb.struct.field("ymin") <= 52.5) & (bb.struct.field("ymax") >= 52.2)
)
```

**Other formats** (Shapefile, GeoJSON, GeoPackage, FlatGeobuf) have no
native reader or writer yet. Read them with `pyogrio`, which returns a
`Wkb` column with the CRS attached, and see "Reading any format with
pyogrio" in `references/geo-recipes.md`.

## Plan-time checks

Geo expressions check dtypes and CRSs when the plan is built, so
`lf.collect_schema()` catches most mistakes before any data is read:
- CRS mismatch;
- `area` on points (pass `allow_non_polygons=True` for 0.0);
- `length` on polygons (pass `allow_non_lines=True` for 0.0, or measure
  `.geo.boundary()` for the perimeter);
- WKB/WKT decoded into the wrong kind or dimension (this one fails at collect).

Call `collect_schema()` after writing a geo query, just as in "From question
to insight". Geo expressions work with `engine="streaming"` and
larger-than-memory scans.

## Gotchas

- **Buffering lon/lat by metres.** `buffer(500)` on EPSG:4326 means 500
  degrees, and it does not raise. Use `to_crs` → `buffer` → `to_crs`.
- **Planar distance on lon/lat.** `distance_method="planar"` returns
  degrees. Leave the default (`"auto"`) for metres.
- **Argument order is x, y.** `geo.point("lon", "lat")`, never
  `("lat", "lon")`. Swapped coordinates usually pass bounds checks.
- **CRS label from a file ≠ `"EPSG:4326"`.** After reading, call
  `.geo.to_crs("EPSG:4326")` before combining it with columns built in code.
- **GeoParquet writing**: set `POLARS_GEOPARQUET_WRITE="1.1"` *and* apply
  `geo.crs_to_projjson(col)` first.
- **Passing `crs=` to `from_wkb` on a column that already has one** raises.
  Leave it out, then `to_crs`.
- **Python scalars are not expressions.** `geo.point(4.9, 52.3)` fails;
  wrap the values in `pl.lit()`.
- **`.geo.x()`/`.y()` keep the source name.** Selecting both without
  `.alias()` raises `DuplicateError`.
- **`to_arrow()` / `to_pandas()` drop the geometry type.** You get plain
  structs or Python objects. Cross library boundaries with `.geo.to_wkb()`
  (recipes file).
- **Aggregating geometries or coordinates.** Constructors such as
  `multi_point_from_points` and `line_string_from_columns` take list
  columns and do not aggregate by themselves. `group_by(...).agg(...)`
  the inputs into lists first, then call them in `with_columns`.
- **`Multi*` components are lists.** On a MultiPolygon, `exterior()` and
  `boundary()` return one item per part, which `length` refuses. Use
  `.geo.parts()` + `explode` first.

## Not yet supported

Check the release notes, because this list is shrinking:
- Spatial joins. They wait on upstream streaming plugins. Use the
  grid-cell join recipe.
- `union` / `dissolve` across rows.
- Named predicates (`intersects`, `within`). Use `relate`.
- Native GeoJSON/Shapefile/GPKG I/O. Use pyogrio, and Shapely for GeoJSON
  output.
- GeoParquet 2.0.
- A Plotly/GeoPandas bridge. Go through WKB.

Do not fall back to `map_elements` with Shapely for anything in the
inventory above. Only reach for Shapely for an operation GeoPolars
genuinely lacks, and only on the rows that need it.

## API reference map

Prefer `polars-mcp` if it can see the installed `geopolars`. Otherwise
fetch `https://docs.geo.pola.rs/api/python/stable/reference/<slug>.html`:

| Need | Slug |
|---|---|
| constructors (`point`, `line_string*`, `polygons_*`, `box`) | `geo/construction` |
| `area`, `length`, `distance`, `bounds`, `centroid` | `geo/measurement` |
| `relate`, `is_*` predicates | `geo/predicates` |
| `buffer`, `simplify`, `intersection`, `difference`, `convex_hull` | `geo/operations` |
| `translate`, `rotate`, `scale`, `snap_to_grid` | `geo/transformation` |
| `set_crs`, `to_crs`, `crs_to_projjson`, `wrap_longitude` | `geo/crs` |
| `force_*`, `reverse`, `add_holes`, `to_polygon` | `geo/modification` |
| `is_valid_*`, `null_out_invalid_*`, `fix_out_of_bounds` | `geo/validity` |
| `x`, `y`, `exterior`, `parts`, `count_coordinates` | `geo/components` |
| `from_wkb`, `to_wkb`, `from_wkt`, `to_wkt` | `geo/encoding` |
| `with_covering` | `io` |
| dtype classes | `datatypes` |
| shared keyword arguments | `common_arguments` |

A single function's page is `geo/api/geopolars.<name>.html`.
