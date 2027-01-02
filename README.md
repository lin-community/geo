# geo

Pure-Lin GIS geometry, WGS84 geodesy, computational geometry, WKT / RFC 7946 GeoJSON / ISO WKB codecs, and bulk-loaded Sort-Tile-Recursive (STR) R-Tree spatial indexing.

- **100% Pure Lin (`[pure]`)**: zero FFI, zero `@Extern`, zero `@Link`, zero external dependencies (only `core` and `std`).
- **Cross-target ready**: verified with `--deny-warnings` on `native`, `x86_64-linux`, and `wasm32-wasi`.

## Features

- **Geometry Model (`geo.geom`)**: `Coord`, `BBox` (`Intersects`, `Contains`, `ContainsBBox`, `Expand`, `Intersection`, `Area`, `MinDistSq`), `Point`, `LineString`, `Polygon` (exterior + interior holes), `MultiPoint`, `MultiLineString`, `MultiPolygon`, `Geometry`, `Feature`, `FeatureCollection`, and structured `GeoError`.
- **Geodesy & Projections (`geo.geodesy`)**: Haversine distance, WGS84 Vincenty inverse & direct formulas (with meridional antipodal fallback), initial/final bearings, destination point, geodesic midpoint, exact spherical trapezoid polygon area (respecting holes & poles), Web Mercator (`EPSG:4326 <-> EPSG:3857`), and Geohash encode/decode/8-way neighbors (with antimeridian wrap).
- **Computational Geometry (`geo.algo`)**: Adaptive Shewchuk exact `Orient2D`, segment-segment intersection (proper crossing, T-junction, collinear overlap), point-to-segment distance, ray-casting & winding-number Point-in-Polygon (holes & exact boundary), shoelace planar area & hole-aware centroid, Andrew's monotone chain Convex Hull, and iterative Douglas-Peucker simplification.
- **Spatial Formats (`geo.format`)**:
  - **WKT**: Full OGC 2D parser & serializer with `EMPTY` variants, scientific notation, and nesting depth guard.
  - **GeoJSON**: Strict RFC 7946 `Geometry`, `Feature`, and `FeatureCollection` parser & serializer.
  - **WKB**: ISO/OGC 2D little-endian (NDR) & big-endian (XDR) + hex parser & serializer with fail-closed pre-allocation bounds checks, non-finite float rejection, and depth limits.
- **Spatial Index (`geo.index`)**: Generic arena-backed `RTree[T]` with Sort-Tile-Recursive (STR) bottom-up bulk loading, dynamic Guttman quadratic-split insertion, `QueryBBox`, Hjaltason-Samet best-first `NearestK` & `NearestKGeodesic`, and `WithinRadius` & `WithinRadiusGeodesic`.

## Quick Start

```lin
import geo

fun main() {
	// 1. WGS84 geodesic distance (London -> New York)
	let london = geo.Coord.FromLonLat(-0.1276, 51.5072)
	let nyc = geo.Coord.FromLonLat(-74.0060, 40.7128)
	let distM = geo.VincentyDistance(london, nyc)
	Println("London -> NYC (m): " + distM.ToString())

	// 2. Parse WKT, convert to GeoJSON and WKB
	match geo.ParseWkt("POLYGON ((0 0, 10 0, 10 10, 0 10, 0 0), (3 3, 3 7, 7 7, 7 3, 3 3))") {
		.Ok(g) => {
			let gj = geo.GeometryToGeoJson(g)
			let wkbHex = geo.ToWkbHex(g, .LittleEndian)
			Println(gj)
			Println(wkbHex)
		}
		.Err(e) => Println(e.ToString())
	}

	// 3. Bulk-loaded STR R-Tree with geodesic k-NN
	let entries = [
		geo.RTreeEntry[String].FromPoint(geo.Coord.FromLonLat(-0.1276, 51.5072), "London"),
		geo.RTreeEntry[String].FromPoint(geo.Coord.FromLonLat(2.3522, 48.8566), "Paris"),
		geo.RTreeEntry[String].FromPoint(geo.Coord.FromLonLat(139.6917, 35.6895), "Tokyo"),
	]
	let index = geo.RTree[String].BulkLoad(entries.AsSlice())
	let nearest = index.NearestKGeodesic(geo.Coord.FromLonLat(0.0, 51.5), 2)
	Println("Nearest: " + nearest[0].item)
}
```

## Module Layout

All public APIs are re-exported from the root `geo` facade (`src/geo.lin`) via `pub import`:

| Submodule | Responsibility |
| --- | --- |
| `geo.geom` | `Coord`, `BBox`, `Point`, `LineString`, `Polygon`, Multi-geometries, `Geometry`, `Feature`, `FeatureCollection`, `GeoError` |
| `geo.geodesy` | Haversine, WGS84 Vincenty inverse/direct, bearings, destination, spherical area, Web Mercator, Geohash |
| `geo.algo` | Exact `Orient2D`, segment intersection, Point-in-Polygon, shoelace area/centroid, Convex Hull, Douglas-Peucker |
| `geo.format` | WKT, RFC 7946 GeoJSON, ISO/OGC WKB (LE/BE/hex) |
| `geo.index` | Bulk-loaded STR `RTree[T]`, dynamic insert, bbox window, best-first k-NN, Euclidean & geodesic radius search |

## Development & Benchmarks

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
lin bench --opt speed --time 100ms --samples 3 .
```

Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `--opt speed --time 100ms --samples 3`) `0.1.3` vs `0.1.4` (flat STR leaf/child arena + inline Hoare quicksort bulk load, stack-backed `MinHeap` + `TopKBound` geodesic k-NN pruning, unrolled 4-limb Shewchuk `Orient2DExact` fast path, bounds-check-hoisted WKB codec & IEEE-754 exponent-mask finiteness check, fast-skip PIP):

| Benchmark | `0.1.3` Median (allocs) | `0.1.4` Median (allocs) | Delta |
| --- | --- | --- | --- |
| `BenchGeoRTreeBulkLoad2000` | `1.3 ms` (`160.1 KB / 286a`) | **`207.8 us`** (**`140.6 KB / 21a`**) | **`-84.6%`** (`6.5x`, `13.6x` fewer allocs) |
| `BenchGeoOrient2DExactCollinear` | `282.1 ns` (`0 B / 0a`) | **`139.8 ns`** (**`0 B / 0a`**) | **`-50.4%`** (`2.02x`) |
| `BenchGeoRTreeNearestKGeodesic2000` | `20.7 us` (`6.2 KB / 5a`) | **`14.4 us`** (**`677 B / 2a`**) | **`-30.6%`** (`9.4x` less heap) |
| `BenchGeoRTreeQueryBBox2000` | `1.8 us` (`947 B / 4a`) | **`1.4 us`** (**`820 B / 3a`**) | **`-22.6%`** |
| `BenchGeoWkbRoundTrip256` | `14.1 us` (`8.2 KB / 5a`) | **`12.1 us`** (**`8.2 KB / 5a`**) | **`-14.7%`** |
| `BenchGeoPointInPolygon256` | `1.2 us` (`0 B / 0a`) | **`1.0 us`** (**`0 B / 0a`**) | **`-12.7%`** |
| `BenchGeoGeohashEncodeDecode` | `288.7 ns` (`16 B / 1a`) | **`265.4 ns`** (**`16 B / 1a`**) | **`-8.1%`** |
| `BenchGeoVincentyInverse` | `893.3 ns` (`0 B / 0a`) | **`856.7 ns`** (**`0 B / 0a`**) | **`-4.1%`** |
| `BenchGeoHaversine1000` | `184.0 us` (`0 B / 0a`) | **`178.2 us`** (**`0 B / 0a`**) | **`-3.2%`** |

## License

Apache-2.0. See [LICENSE](LICENSE).
