# Phase 2：匹配引擎 + 目标推荐 ✅ 已完成

> **目标**：输入设备+地点+时间 → 排序后的推荐拍摄目标列表
> **状态**：✅ 全部完成 (2026-07-06)
> **架构**：匹配逻辑在 `stargazing-core._filtering`，MCP `telescope/impl.py` 做工具包装，SPF 前端展示

## 任务分解

| # | 任务 | 状态 | 说明 |
|---|------|------|------|
| 2.1 | 天体角直径数据 enrich | ✅ | SIMBAD 批量查询完成。core `objects.json`：10,859 天体，99.3% 有角直径 |
| 2.2 | 匹配管线 | ✅ | core `_filtering.py`：`match_telescope_targets()` |
| 2.3 | MCP 工具 | ✅ | `get_telescope_targets` → SPF HTTP + AI MCP 双用 |
| 2.4 | 前端对接 | ✅ | Aladin catalog 叠加 + 推荐列表 + 点击卡片 gotoRaDec |
| 2.5 | 表面亮度计算 | ✅ | `SB = m + 2.5 × log₁₀(π × a × b)` 椭圆面积公式 |

## 2.1 天体角直径 ✅

**数据位置**：`stargazing-core/src/stargazing_core/data/objects.json`

**数据修复 (2026-07-06)**：发现 catalog 中 RA 坐标系统性错误。根因：`download_data.py` 中 SIMBAD 返回 `ra` 为十进制度（float），但脚本统一用 `SkyCoord(unit=hourangle)` 解析，导致 RA ×15。已修复并重新生成 catalog，10,859 天体全部与 SIMBAD 一致。

```
重新生成前: 11,025 天体，RA 全部错误（Dec 正确）
重新生成后: 10,859 天体，RA/Dec 全部与 SIMBAD 一致
角直径覆盖: 10,786/10,859 (99.3%)
```

## 2.2 匹配管线 ✅

实现在 `stargazing-core/src/stargazing_core/_filtering.py`：

```python
def match_telescope_targets(
    config: TelescopeConfig,
    observer: EarthLocation,
    time: Time,
    limit: int = 20,
) -> list[dict]:
```

内部流程：
1. 民用昏影/晨曦时间网格搜索（太阳 < -6°）
2. `filter_candidates_by_lst()` 粗筛（民用子夜 LST ±8h）
3. `score_deep_sky_objects()` 基础评分（高度角+月光，以民用子夜为基准）
4. 晨曦高度角硬过滤（目标在晨曦时 ≥ 20°）
5. 设备过滤（星等 vs 极限星等硬过滤；FOV 填充率 < 0.1 硬过滤）
6. 综合评分：FOV适配 40% + 表面亮度 30% + 滤镜匹配 20% + 高度角 10%
7. 按晨曦高度角升序排列（越低 = 越早落下 = 优先拍摄），FOV 适配分平局决胜
8. 返回 Top N，含 `ra`/`dec`、高度角曲线、观测时段等字段

## 2.3 MCP 工具 ✅

`mcp-stargazing/src/functions/telescope/impl.py`：

```python
@mcp.tool()
async def get_telescope_targets(
    focal_length_mm: float,
    lon: float, lat: float,
    time: str, time_zone: str,
    aperture_mm: float | None = None,
    sensor_width_mm: float | None = None,
    sensor_height_mm: float | None = None,
    sensor_pixel_size_um: float | None = None,
    central_obstruction_pct: float = 0,
    reducer_factor: float = 1.0,
    barlow_factor: float = 1.0,
    mount_type: str = 'equatorial',
    filter_type: str | None = None,
    limit: int = 20,
) -> dict:
```

## 2.4 前端对接 ✅

SPF 前端实现：
- **后端**：`POST /api/telescope/targets` → 调用 core `match_telescope_targets()`
- **匹配按钮**：望远镜面板内 "🎯 匹配拍摄目标"
- **结果卡片**：排名、名称、类型、FOV适配、滤镜匹配、综合评分、晨曦高度角
- **Aladin 跳转**：点击卡片 → `gotoRaDec()` 跳转星图
- **Aladin 叠加**：推荐目标黄色十字标记
- **可折叠面板**：配置区 + 结果区均可折叠

## 评分维度

### 画幅匹配度

天体占画面 10%-60% → 满分；<10% → 线性扣分；更大 → 保持满分（Phase 4 马赛克解决）

### 滤镜匹配度

| 天体类型 | LRGB | Hα | OIII | SII |
|----------|------|----|------|-----|
| 星系 | ★★★ | ★ | — | — |
| 发射星云 | ★★ | ★★★ | ★★★ | ★★ |
| 行星状星云 | ★ | — | ★★★ | — |
| 球状星团 | ★★★ | — | — | — |
| 疏散星团 | ★★★ | — | — | — |
| 超新星遗迹 | ★ | ★★ | ★★★ | ★★ |

## 相关 PR

| 项目 | PR | 状态 |
|------|-----|------|
| stargazing-core | [#4](https://github.com/StarGazer1995/stargazing-core/pull/4) | ✅ merged |
| stargazing-core | [#6](https://github.com/StarGazer1995/stargazing-core/pull/6) | ✅ merged |
| stargazing-core | [#7](https://github.com/StarGazer1995/stargazing-core/pull/7) | ✅ merged — dusk/dawn 时间基准改进 |
| mcp-stargazing | [#44](https://github.com/StarGazer1995/mcp-stargazing/pull/44) | ✅ merged |
| mcp-stargazing | [#45](https://github.com/StarGazer1995/mcp-stargazing/pull/45) | ✅ merged — catalog RA fix |
| SPF | [#77](https://github.com/StarGazer1995/stargazing-place-finder/pull/77) | ✅ merged |
