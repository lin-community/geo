# geo

纯 Lin GIS 几何模型、WGS84 大地测量、计算几何算法、WKT / RFC 7946 GeoJSON / ISO WKB 编解码器与 STR 批量加载 R-Tree 空间索引库。

- **100% 纯 Lin（`[pure]`）**：零 FFI、零 `@Extern`、零 `@Link`、零第三方外部依赖（仅依赖 `core` 与 `std`）。
- **多目标验证**：已在 `native`、`x86_64-linux` 与 `wasm32-wasi` 上通过 `--deny-warnings` 零告警检查。

## 核心能力

- **几何模型（`geo.geom`）**：`Coord`、`BBox`（相交、包含、扩张、交集、面积、最小距离平方）、`Point`、`LineString`、`Polygon`（外环 + 内孔）、`MultiPoint`、`MultiLineString`、`MultiPolygon`、`Geometry`、`Feature`、`FeatureCollection` 与结构化 `GeoError`。
- **大地测量与投影（`geo.geodesy`）**：Haversine 球面距离、WGS84 Vincenty 反算与正算（内置对跖点回退）、初始/终点方位角、目标点与中点计算、精确球面多边形面积（支持孔洞与极区）、Web Mercator（`EPSG:4326 <-> EPSG:3857`）投影，以及 Geohash 编解码与 8 邻域查询（支持跨日界线）。
- **计算几何（`geo.algo`）**：Shewchuk 自适应精确 `Orient2D` 谓词、线段相交（正规交点 / T 型相交 / 共线重叠）、点到线段与折线距离、射线法与环绕数法点在多边形内判定（精确区分外边界、内孔与孔边界）、鞋带公式面积与含孔质心、Andrew 单调链凸包、迭代式 Douglas-Peucker 抽稀。
- **空间格式编解码（`geo.format`）**：
  - **WKT**：完整 OGC 2D 解析与序列化，支持 `EMPTY`、科学计数法与嵌套深度限制。
  - **GeoJSON**：严格 RFC 7946 解析与序列化，支持 `Geometry`、`Feature` 与 `FeatureCollection`。
  - **WKB**：ISO/OGC 2D 小端（NDR）/ 大端（XDR）与十六进制编解码，具备分配前防 OOM 边界校验、非有限浮点拦截、尾随字节校验与深度限制。
- **空间索引（`geo.index`）**：基于扁平数组 Arena 的泛型 `RTree[T]`，支持 Sort-Tile-Recursive（STR）自底向上批量构树、Guttman 二次分裂动态插入、`QueryBBox` 窗口查询、Hjaltason-Samet 优先队列最优优先 `NearestK` / `NearestKGeodesic`，以及欧氏与球面半径检索 `WithinRadius` / `WithinRadiusGeodesic`。

## 快速开始

```lin
import geo

fun main() {
	// 1. WGS84 椭球大地距离（伦敦 -> 纽约）
	let london = geo.Coord.FromLonLat(-0.1276, 51.5072)
	let nyc = geo.Coord.FromLonLat(-74.0060, 40.7128)
	let distM = geo.VincentyDistance(london, nyc)
	Println("London -> NYC (m): " + distM.ToString())

	// 2. WKT 解析并转换为 GeoJSON 与 WKB
	match geo.ParseWkt("POLYGON ((0 0, 10 0, 10 10, 0 10, 0 0), (3 3, 3 7, 7 7, 7 3, 3 3))") {
		.Ok(g) => {
			let gj = geo.GeometryToGeoJson(g)
			let wkbHex = geo.ToWkbHex(g, .LittleEndian)
			Println(gj)
			Println(wkbHex)
		}
		.Err(e) => Println(e.ToString())
	}

	// 3. STR 批量加载 R-Tree 与球面 k-NN 查询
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

## 模块划分

根模块 `src/geo.lin` 通过 `pub import` 统一导出所有子模块的公开类型、常量与函数：

| 子模块 | 职责 |
| --- | --- |
| `geo.geom` | `Coord`、`BBox`、`Point`、`LineString`、`Polygon`、复合几何、`Geometry`、`Feature`、`FeatureCollection`、`GeoError` |
| `geo.geodesy` | Haversine、WGS84 Vincenty 正反算、方位角、球面面积、Web Mercator、Geohash |
| `geo.algo` | 精确 `Orient2D`、线段相交、点在多边形判定、鞋带面积与质心、凸包、Douglas-Peucker 抽稀 |
| `geo.format` | WKT、RFC 7946 GeoJSON、ISO/OGC WKB（LE / BE / Hex） |
| `geo.index` | STR 批量加载 `RTree[T]`、动态插入、窗口查询、最优优先 k-NN、欧氏与球面半径检索 |

## 本地校验与基准

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race -v .
lin test --no-cache --ubsan -v .
lin bench --opt speed --time 100ms --samples 3 .
```

Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`--opt speed --time 100ms --samples 3`）`0.1.3` 与 `0.1.4`（STR 扁平连续叶/子 Arena 与内联 Hoare 快排构树、栈驻留 `MinHeap` + `TopKBound` 球面 k-NN 剪枝、寄存器展开 4-limb Shewchuk `Orient2DExact` 快速路径、边界检查前置 WKB 编解码与 IEEE-754 指数掩码有限性校验、快速跳过 PIP）前后对比：

| 基准项 | `0.1.3` 中位数（分配） | `0.1.4` 中位数（分配） | 变化 |
| --- | --- | --- | --- |
| `BenchGeoRTreeBulkLoad2000` | `1.3 ms`（`160.1 KB / 286a`） | **`207.8 us`**（**`140.6 KB / 21a`**） | **`-84.6%`**（`6.5x`，分配减少 `13.6x`） |
| `BenchGeoOrient2DExactCollinear` | `282.1 ns`（`0 B / 0a`） | **`139.8 ns`**（**`0 B / 0a`**） | **`-50.4%`**（`2.02x`） |
| `BenchGeoRTreeNearestKGeodesic2000` | `20.7 us`（`6.2 KB / 5a`） | **`14.4 us`**（**`677 B / 2a`**） | **`-30.6%`**（堆分配减少 `9.4x`） |
| `BenchGeoRTreeQueryBBox2000` | `1.8 us`（`947 B / 4a`） | **`1.4 us`**（**`820 B / 3a`**） | **`-22.6%`** |
| `BenchGeoWkbRoundTrip256` | `14.1 us`（`8.2 KB / 5a`） | **`12.1 us`**（**`8.2 KB / 5a`**） | **`-14.7%`** |
| `BenchGeoPointInPolygon256` | `1.2 us`（`0 B / 0a`） | **`1.0 us`**（**`0 B / 0a`**） | **`-12.7%`** |
| `BenchGeoGeohashEncodeDecode` | `288.7 ns`（`16 B / 1a`） | **`265.4 ns`**（**`16 B / 1a`**） | **`-8.1%`** |
| `BenchGeoVincentyInverse` | `893.3 ns`（`0 B / 0a`） | **`856.7 ns`**（**`0 B / 0a`**） | **`-4.1%`** |
| `BenchGeoHaversine1000` | `184.0 us`（`0 B / 0a`） | **`178.2 us`**（**`0 B / 0a`**） | **`-3.2%`** |

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
