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

## 架构设计

### 总体方案：后端代理渲染

SPF 后端下载 `.om` 文件 → 解析 → 渲染成 PNG 瓦片 → 前端 Leaflet `L.tileLayer` 消费。

```
浏览器 (Leaflet)              SPF FastAPI (:5001)            Open-Meteo S3
      │                              │                             │
      │ L.tileLayer                  │                             │
      │ /api/weather/tiles/          │                             │
      │   {z}/{x}/{y}.png            │                             │
      │   ?variable=cloud_cover      │                             │
      │   &model=dwd_icon            │                             │
      │   &time=...                  │                             │
      │─────────────────────────────>│                             │
      │                              │ 1. XYZ → bbox 计算          │
      │                              │ 2. 构造 OM 文件 URL         │
      │                              │────────────────────────────>│
      │                              │ 3. HTTP Range 请求 OM 文件   │
      │                              │<────────────────────────────│
      │                              │ 4. omfiles 解析 → NumPy     │
      │                              │ 5. 色标映射 → RGBA PNG      │
      │                              │ 6. LRU 缓存（短 TTL）       │
      │<─────────────────────────────│                             │
      │  256×256 PNG 瓦片            │                             │
```

### 为什么是后端代理而不是前端直连？

| 因素 | 说明 |
|------|------|
| **Leaflet 不兼容 `om://`** | `om://` 协议是 MapLibre/Mapbox 专属，Leaflet 的 `L.tileLayer` 只能用 HTTP(S) 取 PNG |
| **复用现有瓦片架构** | SPF 已有 `tile_renderer.py`（GeoTIFF→PNG），新增 weather tile renderer 是同样模式 |
| **可控的渲染** | 可以自定义云量色标（深蓝=晴空 → 白色=阴天），比 Open-Meteo 默认配色更贴合观星场景 |
| **前端零改动风险** | 就是多一个 `L.tileLayer`，和光污染图层的添加方式一模一样 |

### 为什么不切换 MapLibre？

- Leaflet 生态绑定了 `L.Draw`（分析区域绘制）、`L.markerClusterGroup`（光污染点聚合）、`L.LocateControl`（定位）
- 切换成本 ≈ 重写整个前端交互
- 保持 Leaflet，后端做代理渲染是最小改动方案

## 数据流

### 1. 模型选择

观星场景默认使用 **DWD ICON**：

| 模型 | 原因 |
|------|------|
| `dwd_icon`（全球 11km） | 覆盖全球，免费，云量变量 `cloud_cover` 可用 |
| `dwd_icon_eu`（欧洲 7km） | 欧洲区域更高精度 |
| `ecmwf_ifs025`（全球 25km） | 预报时长 15 天，但分辨率较低 |

空间数据通过 `latest.json` Capture API 自动解析最新模型运行：

```
https://map-tiles.open-meteo.com/data_spatial/dwd_icon/latest.json?variable=cloud_cover
```

### 2. 变量

观星场景优先支持的变量：

| 变量 | 优先级 | 用途 |
|------|--------|------|
| `cloud_cover` | P0 | 云量百分比，观星最核心指标 |
| `cloud_cover_low` | P1 | 低云量 |
| `cloud_cover_mid` | P1 | 中云量 |
| `cloud_cover_high` | P1 | 高云量 |
| `precipitation` | P2 | 降水——雨雪天不能观星 |
| `wind_speed_10m` | P3 | 风速——影响望远镜稳定性 |

### 3. OM 文件读取

```python
from omfiles import OmFileReader
import fsspec

# 打开 S3 上的 OM 文件
url = "https://map-tiles.open-meteo.com/data_spatial/dwd_icon/2026/07/09/0000Z/2026-07-09T0600.om"
with fsspec.open(url) as f:
    reader = OmFileReader(f)
    # 获取指定经纬度窗口的数据
    cloud_cover = reader.read_array(...)  # → NumPy array
```

### 4. 瓦片渲染

参考现有 `tile_renderer.py` 的模式：

- **输入**：XYZ 瓦片坐标 + 天气变量 + 模型 + 时间
- **中间**：XYZ → Web Mercator 经纬度 bounds → OM 文件窗口读取 → NumPy 数组
- **输出**：256×256 RGBA PNG

### 5. 缓存策略

| 参数 | 值 | 理由 |
|------|-----|------|
| **缓存位置** | 内存 LRU（同 `tile_renderer.py`） | 简单，无需外部存储 |
| **最大缓存** | 500 瓦片 | 和光污染瓦片一致 |
| **TTL** | **15 分钟（900s）** | 天气数据更新频率 ~1h，但云量在数十分钟内变化不大 |
| **缓存键** | `{model}/{variable}/{reference_time}/{z}/{x}/{y}` | 区分不同模型运行和变量 |

> 光污染瓦片 TTL 是 3600s（数据基本不变），天气瓦片 TTL 应更短。

## 实现计划

### Step 1：依赖引入（SPF）

在 `pyproject.toml` 添加 `omfiles`：

```toml
dependencies = [
    ...
    "omfiles>=1.2.0",
    "fsspec>=2024.0.0",  # 如果还没有的话
]
```

### Step 2：后端瓦片渲染器（SPF）

新建 `src/server/weather_tile_renderer.py`：

- `tile_to_bbox(z, x, y)` — XYZ 瓦片坐标 → 经纬度 bounds（复用现有函数）
- `fetch_om_data(model, variable, time, bbox)` — 从 Open-Meteo S3 下载 OM 文件片段
- `render_weather_tile(data, variable)` — NumPy 数组 → 色标映射 → PNG
- `render_tile(z, x, y, model, variable, time)` — 完整渲染管线
- LRU 缓存 + 线程安全

**云量色标设计**（观星优化）：

```python
# 蓝=晴空(0% 云) → 白=多云 → 灰=阴天(100% 云)
CLOUD_CMAP_STOPS = [
    (0.00, (0, 0, 0, 0)),        # 0% → 完全透明（下方光污染数据可见）
    (0.10, (0, 0, 180, 60)),     # 10% → 深蓝半透明
    (0.30, (0, 100, 255, 90)),   # 30% → 浅蓝
    (0.50, (180, 180, 180, 120)),# 50% → 灰色
    (0.70, (220, 220, 220, 160)),# 70% → 浅白
    (0.90, (255, 255, 255, 200)),# 90% → 白色近不透明
]
```

> 低云量区域几乎透明，让光污染图层透出；高云量区域变白遮挡，形成直观的"哪里可以观测"热力图。

### Step 3：后端 API 路由（SPF）

在 `src/server/main.py` 或在路由文件中新增：

```
GET /api/weather/tiles/{z}/{x}/{y}.png
    ?variable=cloud_cover
    &model=dwd_icon
    &time=2026-07-09T06:00:00Z   # 可选，默认 latest
```

### Step 4：前端 UI（SPF）

在 `template.html` 中新增图层控制，在 `app.js` 中添加：

```javascript
// 天气云量瓦片图层
weatherTileLayer = L.tileLayer(
    `${API_CONFIG.baseUrl}/api/weather/tiles/{z}/{x}/{y}.png?variable=cloud_cover&model=dwd_icon`,
    {
        maxZoom: 12,
        opacity: 0.7,
        attribution: 'Weather data © Open-Meteo / DWD'
    }
);

// 图层切换控件
// 默认关闭，用户手动开启
```

- 新增"🌤️ 云量"按钮在侧边栏，切换天气图层显示/隐藏
- 支持切换天气变量（云量/降水/风）
- 时间滑块或显示当前预报时间

### Step 5：MCP 工具衔接（mcp-stargazing）

后续可以新增 `get_weather_map_tiles` MCP 工具，让 AI 客户端也能获取瓦片 URL。

## 风险与注意事项

| 风险 | 缓解 |
|------|------|
| **OM 格式 API 不稳定** | Open-Meteo 标记为 experimental，但 `omfiles` 已到 v1.2.0 且遵循语义版本。锁定主版本号 |
| **S3 延迟** | Capture API 每次额外 0.5-1s。用 LRU 缓存抵消 |
| **数据保留仅 7 天** | 空间数据超过 7 天被清除。对实时/近期查询足够，但历史回看不支持 |
| **GPL-2.0 许可证** | `omfiles` 是 GPL-2.0，SPF 是 MIT。需要确认兼容性：GPL-2.0 依赖可以作为动态链接使用，只要不修改和分发 `omfiles` 代码本身 |
| **瓦片渲染性能** | OM 文件可能很大（全球 11km 网格 ≈ 3600×1800）。只读需要的窗口，利用块读取 |

## 相关链接

- [Open-Meteo File Protocol 研究](https://github.com/open-meteo/weather-map-layer)
- [python-omfiles 文档](https://open-meteo.github.io/python-omfiles/)
- [OM 文件格式规范](https://github.com/open-meteo/om-file-format)
- [Open-Meteo 空间数据模型列表](https://github.com/open-meteo/open-data)
