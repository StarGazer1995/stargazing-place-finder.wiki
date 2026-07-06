# Phase 2：匹配引擎 + 目标推荐

> **目标**：输入设备+地点+时间 → 排序后的推荐拍摄目标列表
> **依赖**：Phase 1 ✅ 完成
> **架构**：匹配逻辑在 `stargazing-core._filtering`，MCP `telescope/impl.py` 做工具包装

## 任务分解

| # | 任务 | 状态 | 说明 |
|---|------|------|------|
| 2.1 | 天体角直径数据 enrich | ✅ 已完成 | SIMBAD `galdim_*` 批量查询完成。core `objects.json`：11,025 天体，10,951（99.3%）有角直径数据 |
| 2.2 | 匹配管线 | 待实现 | core `_filtering.py` 新增 `match_telescope_targets()`：候选粗筛 → 设备过滤 → 综合评分 → Top N |
| 2.3 | MCP 工具 | 待实现 | `get_telescope_targets` → SPF HTTP + AI MCP 双用 |
| 2.4 | 前端对接 | 后续 | Aladin `addCatalog()` + 推荐列表 + 详情 popup |
| 2.5 | 表面亮度计算 | 待实现 | 椭圆面积公式（已有长轴/短轴数据） |

## 2.1 天体角直径 ✅ 已完成

**数据位置**：`stargazing-core/src/stargazing_core/data/objects.json`

字段：`angular_size_maj_arcmin`、`angular_size_min_arcmin`、`angular_size_pa_deg`

```
Total:     11,025
With size: 10,951 (99.3%)
Without:      74 (0.7%) — 全部为脏数据 (type=err/?/空)
```

无角直径的天体通过 `get_angular_size_fallback()` 按类型估算。

## 2.2 匹配管线（待实现）

```
位置+时间 → 候选粗筛（复用 filter_candidates_by_lst）
         → 设备过滤
             角直径 vs 画幅（10%-60% 最优）
             星等 vs 极限星等
             滤镜 vs 类型（Hα→发射星云, OIII→行星状星云）
         → 综合评分
             画幅占比 40%
             表面亮度 30%
             滤镜匹配 20%
             高度角 10%
         → Top N 输出
```

### 已有能力（来自 stargazing-core）

| 函数 | 用途 |
|------|------|
| `filter_candidates_by_lst(raw_objects, lst_deg)` | LST ±8h 粗筛 |
| `score_deep_sky_objects(candidates, time, observer, moon_coord, illum)` | 基础评分（高度角+月光+catalog） |
| `DeepSkyCatalog` / `load_objects()` | 11,025 天体目录 |
| `TelescopeConfig.compute_optics()` | FOV、极限星等、采样率、Dawes 极限 |

### 需新增

在 core `_filtering.py` 新增 `match_telescope_targets()`：

```python
def match_telescope_targets(
    config: TelescopeConfig,
    observer: EarthLocation,
    time: Time,
    moon_altaz: tuple[float, float],
    moon_illum: float,
    limit: int = 20,
) -> list[dict]:
    """Recommend astrophotography targets for a telescope setup."""
    # 1. 粗筛
    # 2. 设备过滤（画幅/星等/滤镜）
    # 3. 综合评分
    # 4. 返回 Top N
```

## 2.3 MCP 工具（待实现）

`mcp-stargazing/src/functions/telescope/impl.py`：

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

调用 core 的 `match_telescope_targets()`，组装返回结果。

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
