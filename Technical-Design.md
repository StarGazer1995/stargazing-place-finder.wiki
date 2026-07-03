# Technical Design

## 望远镜配置模型

Phase 1 先用简版（焦距+传感器），Phase 2 扩展为完整模型。

### Phase 1 参数（纯前端）

```javascript
// 前端 JS 对象
{
  focal_length_mm: 250,
  sensor_width_mm: 23.5,
  sensor_height_mm: 15.7,
}
```

### Phase 2 完整模型（后端 Pydantic）

```python
class TelescopeConfig(BaseModel):
    # 光学
    aperture_mm: float = Field(ge=1, le=1000)
    focal_length_mm: float = Field(ge=1, le=10000)
    central_obstruction_pct: float = Field(default=0, ge=0, le=50)

    # 相机（可选）
    sensor_width_mm: float | None = None
    sensor_height_mm: float | None = None
    sensor_pixel_size_um: float | None = None

    # 配件
    reducer_factor: float = Field(default=1.0)
    barlow_factor: float = Field(default=1.0)
    filter_type: str | None = None  # broadband, narrowband(Hα), narrowband(OIII), ...

    # 架台
    mount_type: str = "equatorial"
    guiding_supported: bool = False
```

### 派生计算

```
有效焦距 = focal_length × reducer_factor × barlow_factor
焦比 = 有效焦距 / aperture_mm
FOV_w = 2 × atan(sensor_w / (2 × 有效焦距))
FOV_h = 2 × atan(sensor_h / (2 × 有效焦距))
像元采样 = 206.265 × pixel_size_um / 有效焦距  [arcsec/pixel]
极限星等 ≈ 2 + 5 × log₁₀(aperture_mm)
```

## 匹配算法

### 阶段 1：候选粗筛（复用 `calculate_nightly_forecast`）

- 近中天（|RA - LST| < 90°）
- 高度角 > 20°
- 排除月光盲区（天体离月亮 < 15° 直接过滤）

### 阶段 2：设备过滤

- 累积星等 ≤ 极限星等
- FOV fill ratio 在合理范围（避免太小或太大）
- 表面亮度可探测
- 滤镜 ↔ 天体类型匹配

### 阶段 3：综合评分

```python
score = (
    fov_fit_score * 0.40      # 画幅适配
    + sb_score * 0.30          # 表面亮度
    + filter_match * 0.20      # 滤镜匹配
    + altitude_bonus * 0.10    # 高度角
)
```

### 阶段 4：输出

按 score 降序 → Top N，附带推荐理由和拍摄建议。

## Aladin Lite 计算服务（调研结果）

Aladin Lite 内置了这些后端查询能力：

| API | 后端 | 用途 |
|-----|------|------|
| `gotoObject(name)` | CDS Sesame | 名称 → 坐标解析 |
| `catalogFromSimbad(target, radius)` | CDS SIMBAD | 锥形搜索 + 天体属性 |
| `catalogFromVizieR(catId, target, radius)` | CDS VizieR | 任意星表查询 |
| `catalogFromNED(target, radius)` | NASA NED | 河外天体 |
| `adjustFovForObject(name)` | SIMBAD | 查询角直径 → 自动调 FOV |
| `getFovCorners()` | 本地 WASM | 视场角坐标 |
| `pix2world() / world2pix()` | 本地 WASM | 像素 ↔ 天球坐标 |

**结论**：Aladin 的"计算服务"本质是 CDS 后端代理，适合前端交互式查询，不适合批量匹配管线。Phase 2 匹配引擎用 `astroquery.simbad` 在后端做批量查询。

## 端到端架构（Phase 2 完成后）

```
SPF Web UI
├── Leaflet 地图（地点搜索）
├── Aladin Lite 星图（FOV + 推荐标记）
├── 望远镜参数面板
└── 推荐列表面板
        │
        │ HTTP (MCP 协议)
        ▼
mcp-stargazing
├── telescope/impl.py  ← get_telescope_targets
├── celestial.py       ← 天体计算
├── objects.json       ← 深空天体
└── placefinder.py     ← 桥接 SPF
```
