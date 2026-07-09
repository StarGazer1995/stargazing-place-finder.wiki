# Phase 5：天气云量瓦片叠加

> 状态：**📋 Planning** | 2026-07-09

## 动机

观星规划的核心瓶颈是**云量**——光污染数据可以提前获取，但云量是实时变化的。当前系统痛点：

1. **天气查询是点状的** — `get_weather_by_position` 只返回单个经纬度的天气，无法看到"哪片区域云最少"
2. **planning 工具在盲猜** — 候选地点逐个查天气，然后比分数。如果能一眼看到云量分布，可以直接跳过低云区
3. **前端只有光污染图层** — 用户看不到天气实况叠加，需要切到其他天气预报网站

**目标**：在 SPF 前端地图上叠加**云量瓦片图层**，让用户同时看到光污染 + 云量，快速判断最佳观测区域。

## 关键发现：不需要自己写 C++/Rust！

Open-Meteo 已有完整的 OM 文件格式生态系统：

| 层 | 技术 | 状态 |
|----|------|------|
| **数据** | `.om` 文件托管在 AWS S3 (`map-tiles.open-meteo.com`) | ✅ 生产运行 |
| **C 库** | [`open-meteo/om-file-format`](https://github.com/open-meteo/om-file-format) | ✅ 底层实现 |
| **Rust 绑定** | [`open-meteo/rust-omfiles`](https://github.com/open-meteo/rust-omfiles) | ✅ 可用 |
| **Python 绑定** | [`open-meteo/python-omfiles`](https://github.com/open-meteo/python-omfiles) → PyPI `omfiles` v1.2.0 | ✅ **稳定版** |
| **macOS ARM64 wheel** | 预编译 wheel，直接 `pip install` | ✅ 支持 |

**结论**：直接 `pip install omfiles` 即可在 Python 中解析 `.om` 文件，返回 NumPy 数组。完全不需要写 C++/Rust FFI。

## 设计决策：核心逻辑放 `stargazing-core`

```
┌──────────────────────────────────────────────────┐
│              stargazing-core (NEW)                │
│                                                   │
│  _weather.py                                      │
│  ├── WeatherModel, WeatherVariable (枚举)         │
│  ├── OmWeatherReader (omfiles 封装)               │
│  │   ├── open(model, time) → reader              │
│  │   ├── read_window(variable, bbox) → NumPy     │
│  │   └── capture_metadata(model) → 元数据         │
│  ├── weather_tile_bounds(z, x, y) → bbox          │
│  ├── render_tile_data(data, variable) → RGBA     │
│  └── WeatherTileCache (LRU + TTL)                │
│                                                   │
│  公共 API 导出：                                   │
│  - OmWeatherReader                                │
│  - weather_tile_bounds()                          │
│  - render_weather_tile()                          │
│  - WeatherModel, WeatherVariable                  │
│  - WeatherTileCache                               │
└────────────┬─────────────────────────────────────┘
             │                                  │
             │ from stargazing_core import      │ from stargazing_core import
             │   OmWeatherReader, ...           │   OmWeatherReader, ...
             │                                  │
┌────────────▼──────────────────┐  ┌────────────▼──────────────────────────┐
│          SPF (:5001)           │  │        mcp-stargazing (:3001)          │
│                                │  │                                       │
│  weather_tile_renderer.py      │  │  functions/weather_tiles/impl.py      │
│  （薄层：HTTP → core → PNG）    │  │  （MCP 工具：tile URL 构造 + 数据查询） │
│                                │  │                                       │
│  GET /api/weather/tiles/       │  │  get_weather_map_tiles()              │
│    {z}/{x}/{y}.png             │  │  get_spatial_weather_data()           │
└────────────────────────────────┘  └───────────────────────────────────────┘
```

**为什么放 core？**

| 理由 | 说明 |
|------|------|
| **共享计算** | OM 解析和 NumPy 提取是两个消费者都需要的，放 core 避免重复实现 |
| **算力集中** | OM 解压（FastPFOR SIMD）是 CPU 密集型，core 做优化一次受益两方 |
| **遵循现有边界** | core 已有 `_filtering`（DSO 匹配）、`_moon`（月相计算）等计算模块，`_weather` 是同一模式 |
| **测试集中** | 核心逻辑的单元测试和 diff-cover 在一个地方管理 |
| **SPF 保持薄** | SPF 的 `weather_tile_renderer.py` 只做 HTTP → core → PNG 的胶水，和现有 `tile_renderer.py` 一致 |

## 架构：后端代理渲染

整体数据流：

```
浏览器 (Leaflet)          SPF FastAPI (:5001)           stargazing-core          Open-Meteo S3
      │                         │                             │                       │
      │ L.tileLayer             │                             │                       │
      │ /api/weather/tiles/     │                             │                       │
      │   {z}/{x}/{y}.png       │                             │                       │
      │────────────────────────>│                             │                       │
      │                         │ OmWeatherReader.open(       │                       │
      │                         │   model, time)              │                       │
      │                         │────────────────────────────>│                       │
      │                         │                             │ fsspec + omfiles      │
      │                         │                             │──────────────────────>│
      │                         │                             │  下载 OM 文件片段      │
      │                         │                             │<──────────────────────│
      │                         │                             │                       │
      │                         │   reader.read_window(       │                       │
      │                         │     variable, bbox)         │                       │
      │                         │────────────────────────────>│                       │
      │                         │     NumPy array (256×256)   │                       │
      │                         │<────────────────────────────│                       │
      │                         │                             │                       │
      │                         │ render_weather_tile(data)   │                       │
      │                         │────────────────────────────>│                       │
      │                         │     RGBA PNG bytes          │                       │
      │                         │<────────────────────────────│                       │
      │    256×256 PNG          │                             │                       │
      │<────────────────────────│                             │                       │
```

## 数据流

### 1. 天气模型

观星场景默认使用 **DWD ICON**：

| 模型 ID | 覆盖 | 分辨率 | 预报时长 | 更新 |
|---------|------|--------|---------|------|
| `dwd_icon` | 全球 | ~11 km | 7.5 天 | 每 6h |
| `dwd_icon_eu` | 欧洲 | ~7 km | 5 天 | 每 3h |
| `dwd_icon_d2` | 中欧 | ~2 km | 2 天 | 每 3h |
| `ecmwf_ifs025` | 全球 | ~25 km | 15 天 | 每 6h |
| `ncep_gfs013` | 全球 | ~13 km | 16 天 | 每 6h |

空间数据通过 Capture API 自动解析最新运行：

```
https://map-tiles.open-meteo.com/data_spatial/dwd_icon/latest.json?variable=cloud_cover
```

### 2. 天气变量

| 变量 | 优先级 | 单位 | 数值范围 | 用途 |
|------|--------|------|---------|------|
| `cloud_cover` | P0 | % | 0–100 | 总云量，观星最核心指标 |
| `cloud_cover_low` | P1 | % | 0–100 | 低云量——遮挡低空天体 |
| `cloud_cover_mid` | P1 | % | 0–100 | 中云量 |
| `cloud_cover_high` | P1 | % | 0–100 | 高云量——影响透明度 |
| `precipitation` | P2 | mm | 0–100+ | 降水——雨雪天不能观星 |
| `wind_speed_10m` | P3 | km/h | 0–200+ | 风速——影响望远镜稳定性 |

### 3. 云量色标设计（观星优化）

```python
# 低云量 → 透明/蓝色（晴空） → 白色（多云） → 灰色不透明（阴天）
CLOUD_CMAP_STOPS = [
    (0.00, (  0,   0,   0,   0)),   # 0%  → 完全透明，光污染数据透出
    (0.10, (  0,   0, 180,  60)),   # 10% → 深蓝半透明
    (0.30, (  0, 100, 255,  90)),   # 30% → 浅蓝
    (0.50, (180, 180, 180, 120)),   # 50% → 灰色
    (0.70, (220, 220, 220, 160)),   # 70% → 浅白
    (0.90, (255, 255, 255, 200)),   # 90% → 白色近不透明
]
```

> 低云量区域几乎透明，让光污染图层透出；高云量区域变白遮挡，形成直观的"哪里可以观测"热力图。

### 4. 缓存策略

| 参数 | 值 | 理由 |
|------|-----|------|
| **缓存位置** | 内存 LRU | 简单，和 `tile_renderer.py` 一致 |
| **最大条目** | 500 | 和光污染瓦片一样 |
| **TTL** | 15 分钟（900s） | 天气数据 ~1h 更新，15min 平衡新鲜度和命中率 |
| **缓存键** | `{model}/{variable}/{ref_time}/{z}/{x}/{y}` | 区分模型运行+变量 |

## 实现计划

### Step 1：`stargazing-core` — 新增 `_weather.py` 模块

**文件**：`src/stargazing_core/_weather.py`

**新增依赖**（`pyproject.toml`）：

```toml
dependencies = [
    ...
    "omfiles>=1.2.0",
]
```

> 注：`omfiles` 依赖 Rust FFI（PyO3），需要目标平台有预编译 wheel（目前支持 macOS ARM64、Linux x86_64/aarch64、Windows x64/ARM64）

**模块内容**：

```python
# ── 枚举 ──
class WeatherModel(StrEnum):
    DWD_ICON = "dwd_icon"
    DWD_ICON_EU = "dwd_icon_eu"
    ECMWF_IFS025 = "ecmwf_ifs025"
    NCEP_GFS013 = "ncep_gfs013"

class WeatherVariable(StrEnum):
    CLOUD_COVER = "cloud_cover"
    CLOUD_COVER_LOW = "cloud_cover_low"
    CLOUD_COVER_MID = "cloud_cover_mid"
    CLOUD_COVER_HIGH = "cloud_cover_high"
    PRECIPITATION = "precipitation"
    WIND_SPEED_10M = "wind_speed_10m"

# ── OM 文件读取器 ──
class OmWeatherReader:
    """Open-Meteo 空间天气数据读取器。
    
    封装 omfiles + fsspec，通过 Capture API 自动解析最新模型运行，
    利用 OM 格式的块读取能力只下载需要的空间窗口。
    """
    
    def __init__(self, model: WeatherModel, time: str | None = None):
        """初始化读取器。
        
        Args:
            model: 天气模型
            time: ISO 时间字符串。None 表示用 latest Capture API
        """
        ...
    
    @property
    def reference_time(self) -> str: ...
    @property
    def valid_times(self) -> list[str]: ...
    @property
    def available_variables(self) -> list[str]: ...
    
    def read_window(
        self,
        variable: WeatherVariable,
        north: float, south: float,
        east: float, west: float,
        shape: tuple[int, int] | None = None,
    ) -> np.ndarray:
        """读取指定地理窗口的天气数据。
        
        利用 OM 格式块读取，只下载和解压覆盖窗口的块。
        
        Returns:
            2D NumPy float32 数组，shape 为 (height, width)。
        """
        ...

# ── 瓦片坐标工具 ──
def weather_tile_bounds(z: int, x: int, y: int) -> tuple[float, float, float, float]:
    """XYZ 瓦片 → Web Mercator 经纬度 bounds (north, south, east, west)。"""
    ...

# ── 渲染 ──
def render_weather_tile(
    data: np.ndarray,
    variable: WeatherVariable,
) -> bytes:
    """NumPy 数组 → RGBA PNG 字节。
    
    根据变量类型选择色标（云量=蓝→白，降水=浅蓝→深蓝，风=绿→红）。
    """
    ...

# ── 缓存 ──
class WeatherTileCache:
    """线程安全的 LRU 瓦片缓存（内存）。"""
    def get(key: str) -> bytes | None: ...
    def set(key: str, data: bytes) -> None: ...
    def clear() -> None: ...
```

**公共 API**（`__init__.py` 新增导出）：

```python
from stargazing_core._weather import (
    OmWeatherReader,
    WeatherModel,
    WeatherTileCache,
    WeatherVariable,
    render_weather_tile,
    weather_tile_bounds,
)
```

**测试**：`tests/test_weather.py`

- `test_weather_model_enum` — 枚举值正确
- `test_weather_variable_enum` — 枚举值正确
- `test_tile_bounds` — 已知 z/x/y → 正确经纬度范围
- `test_reader_capture_metadata` — 用 mock fsspec 验证 Capture API URL 构造
- `test_reader_read_window_shape` — 返回正确的 NumPy shape
- `test_render_cloud_tile` — 合成数据 → PNG bytes 非空 + 尺寸正确
- `test_render_precip_tile` — 不同变量不同色标
- `test_cache_lru_eviction` — 超容量时淘汰最旧条目
- `test_cache_ttl_expiry` — TTL 过期后返回 None

### Step 2：`stargazing-place-finder` — 后端瓦片路由

**新增依赖**：需要更新 `stargazing-core` 最低版本。

**文件**：`src/server/weather_tile_routes.py`（或直接在 `main.py` 中加路由）

```python
from stargazing_core import OmWeatherReader, WeatherModel, WeatherVariable
from stargazing_core import weather_tile_bounds, render_weather_tile

@app.get("/api/weather/tiles/{z}/{x}/{y}.png")
async def weather_tile(
    z: int, x: int, y: int,
    variable: str = "cloud_cover",
    model: str = "dwd_icon",
    time: str | None = None,
):
    """代理渲染天气瓦片为 PNG。"""
    # 1. 从缓存取
    cache_key = f"{model}/{variable}/{time or 'latest'}/{z}/{x}/{y}"
    cached = WEATHER_CACHE.get(cache_key)
    if cached:
        return Response(content=cached, media_type="image/png")
    
    # 2. OM 数据 → NumPy
    reader = OmWeatherReader(WeatherModel(model), time)
    north, south, east, west = weather_tile_bounds(z, x, y)
    data = await asyncio.to_thread(
        reader.read_window, WeatherVariable(variable),
        north, south, east, west, (256, 256)
    )
    
    # 3. NumPy → PNG
    png = await asyncio.to_thread(render_weather_tile, data, WeatherVariable(variable))
    WEATHER_CACHE.set(cache_key, png)
    return Response(content=png, media_type="image/png")
```

> SPF 层的代码量极小（~30 行），所有计算逻辑在 core。

### Step 3：`stargazing-place-finder` — 前端 UI

在 `template.html` / `app.js` 中新增：

```javascript
// 天气云量瓦片图层（默认隐藏）
let weatherTileLayer = null;

function toggleWeatherLayer() {
    if (weatherTileLayer) {
        map.removeLayer(weatherTileLayer);
        weatherTileLayer = null;
    } else {
        weatherTileLayer = L.tileLayer(
            `${API_CONFIG.baseUrl}/api/weather/tiles/{z}/{x}/{y}.png?variable=cloud_cover&model=dwd_icon`,
            {
                maxZoom: 12,
                opacity: 0.7,
                attribution: 'Weather © Open-Meteo / DWD'
            }
        ).addTo(map);
    }
}
```

- 新增 "🌤️ 云量" 按钮在侧边栏图层控制区
- 可选：下拉切换天气变量（云量/降水/风）
- 可选：显示当前预报参考时间

### Step 4：`mcp-stargazing` — MCP 工具（可选，后续）

```python
@mcp.tool()
async def get_spatial_weather_data(
    south: float, west: float, north: float, east: float,
    variable: str = "cloud_cover",
    model: str = "dwd_icon",
    time: str | None = None,
) -> dict:
    """获取指定区域的天气空间数据（NumPy → JSON 网格）。
    
    用于 AI 客户端分析区域天气分布，不需要渲染 PNG。
    """
    ...
```

## 风险与注意事项

| 风险 | 缓解 |
|------|------|
| **`omfiles` GPL-2.0 vs core MIT** | `omfiles` 作为 PyPI 依赖动态链接（`pip install`），不修改和分发其代码。GPL-2.0 允许作为独立库动态使用。但仍建议做好法律确认 |
| **OM 格式 API 不稳定** | 锁定 `omfiles>=1.2,<2` |
| **S3 延迟** | Capture API 每次额外 0.5-1s。LRU 缓存抵消 |
| **数据保留仅 7 天** | 空间数据超 7 天清除。对实时/近期足够，历史回看不支持 |
| **CI 覆盖率要求** | core 强制 100% diff-cover。weather 模块需要用 mock fsspec 做完整测试 |
| **平台 wheel 覆盖** | `omfiles` 需要 Rust 编译。当前预编译 wheel 覆盖 macOS ARM64 + Linux + Windows。若出现新平台需确认 |

## 相关链接

- [Open-Meteo File Protocol 研究](https://github.com/open-meteo/weather-map-layer)
- [python-omfiles 文档](https://open-meteo.github.io/python-omfiles/)
- [OM 文件格式规范](https://github.com/open-meteo/om-file-format)
- [Open-Meteo 空间数据模型列表](https://github.com/open-meteo/open-data)
- [stargazing-core 仓库](https://github.com/StarGazer1995/stargazing-core)
