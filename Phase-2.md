# Phase 2：匹配引擎 + 目标推荐

> **目标**：输入设备+地点+时间 → 排序后的推荐拍摄目标列表
> **依赖**：Phase 1 完成
> **放置**：mcp-stargazing 新增 `src/functions/telescope/impl.py`

## 任务分解

| # | 任务 | 说明 |
|---|------|------|
| 2.1 | 天体角直径数据 enrich | 混合方案：Messier 110 全量 + 亮 NGC ~200，其余 SIMBAD 按需 |
| 2.2 | 匹配管线 | 候选粗筛 → 设备过滤 → 综合评分 → Top N |
| 2.3 | MCP 工具 | `get_telescope_targets` → SPF HTTP + AI MCP 双用 |
| 2.4 | 前端对接 | Aladin `addCatalog()` + 推荐列表 + 详情 popup |
| 2.5 | 表面亮度计算 | 圆形近似，后续升级椭圆轮廓 |

## 核心数据缺口 — SIMBAD 调研 ✅

### 天体角直径

**SIMBAD `galdim_*` 字段对所有类型天体有效**（不限于星系）：

| 字段 | 含义 | 单位 |
|------|------|------|
| `galdim_majaxis` | 长轴角直径 | arcmin |
| `galdim_minaxis` | 短轴角直径 | arcmin |
| `galdim_angle` | 位置角 (PA) | degree |

**实测覆盖率**（2026-07-04）：

| 对象 | 类型 | majaxis | minaxis | PA |
|------|------|---------|---------|-----|
| M31 | Galaxy | 199.5' | 70.8' | 35° |
| M42 | HII Nebula | 66.0' | 66.0' | 90° |
| M13 | Globular Cluster | 33.0' | 33.0' | — |
| M45 | Open Cluster | 76.9' | 76.9' | — |
| M57 | Planetary Nebula | 1.2' | 1.2' | 90° |
| M1 | Supernova Remnant | 7.0' | 5.0' | — |
| M51 | Galaxy | 9.0' | 7.8' | 28° |
| M27 | Planetary Nebula | 6.7' | 6.7' | 90° |
| M33 | Galaxy | 60.3' | 35.5' | 22° |
| NGC 7000 | Emission Nebula | — | — | 无数据 |

**9/10 有数据**，仅超大不规则天体（如北美洲星云）缺失。

### Phase 2 实现策略

```
Simbad.add_votable_fields('galdim_majaxis', 'galdim_minaxis', 'galdim_angle')
```

- **批量 enrich**：对 objects.json 中 ~10,000 个天体批量查询 SIMBAD
  - 预计 ~90% 有有效数据
  - 无数据天体标记 `angular_size=null`，匹配时回退到类型估算
- **本地缓存**：enrich 后的结果写入新字段（`angular_size_maj_arcmin`、`angular_size_min_arcmin`、`angular_size_pa_deg`）
- **按需补查**：新增天体（用户搜索 SIMBAD 解析的）实时查询

### 表面亮度

累积星等 ≠ 可视亮度。展源（星系、星云）需要表面亮度：
```
SB = m + 2.5 × log₁₀(area)   [mag/arcmin²]
```
有长轴/短轴后可直接计算椭圆面积，精度优于圆形近似。

## 匹配管线

```
位置+时间 → 候选粗筛 (LST ±6h, 高度角>20°, 排除月光)
         → 设备过滤 (角直径 vs 画幅, 星等 vs 口径, 滤镜 vs 类型)
         → 综合评分 (画幅占比40% + 表面亮度30% + 滤镜匹配20% + 高度角10%)
         → Top N 输出
```

## 评分维度

### 画幅匹配度

天体占画面 10%-60% → 最优；<10% → 太小扣分；>100% → 超出画幅

### 滤镜匹配度

| 天体类型 | LRGB | Hα | OIII | SII |
|----------|------|----|------|-----|
| 星系 | ★★★ | ★ | — | — |
| 发射星云 | ★★ | ★★★ | ★★★ | ★★ |
| 行星状星云 | ★ | — | ★★★ | — |
| 球状星团 | ★★★ | — | — | — |
| 疏散星团 | ★★★ | — | — | — |
| 超新星遗迹 | ★ | ★★ | ★★★ | ★★ |

## MCP 工具

```python
@mcp.tool()
async def get_telescope_targets(
    config: TelescopeConfig,
    lon: float,
    lat: float,
    time: str,
    time_zone: str,
    limit: int = 20,
) -> dict[str, Any]:
    """Recommend astrophotography targets for a telescope setup."""
```

直接 import 本地 `celestial.py`，无需共享包。

## 输出模型

```python
class TelescopeTarget:
    name: str
    type: str
    magnitude: float
    surface_brightness: float | None
    angular_size_arcmin: float | None
    altitude: float
    azimuth: float
    fov_fill_ratio: float           # 画幅占比
    fov_fit_score: float             # 画幅适配分
    sampling_arcsec_per_pixel: float | None
    filter_match_score: float
    suitability_score: float         # 综合推荐分 (0-100)
    recommended_sub_exposure_s: int | None
    recommended_total_integration_min: int | None
```
