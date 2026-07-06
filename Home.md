# 望远镜天体匹配推荐 — 功能设计 Wiki

> 状态：**Phase 1 ✅ 已完成，Phase 2 实现中** | 2026-07-06

## 动机

现有系统能够找到好的观星地点、推荐当晚适合观看的天体（星等/高度角/月光），但推荐都是 **"肉眼/通用"视角** —— 不考虑用户的具体设备。

一台 80mm 折射镜 + APS-C 相机，和一台 14" SCT + 全画幅冷冻相机，适合拍摄的目标完全不同。

**核心问题**：给定我的望远镜/相机配置，今晚在这个地点适合拍哪些天体？

## 实现路线图

### Phase 1：可视化闭环 ✅

> 纯前端，零后端改动

- 嵌入 Aladin Lite v3 星图
- 地图 ↔ 星图切换按钮
- 望远镜参数面板 + 设备预设
- FOV 画幅框渲染 + 实时更新

详见 [Phase 1](Phase-1)

### Phase 2：匹配引擎 + 目标推荐 ← 当前

> 匹配逻辑在 stargazing-core，MCP 做工具包装

| # | 任务 | 状态 |
|---|------|------|
| 2.1 | 天体角直径数据 enrich | ✅ 已完成 — 11,025 天体，99.3% 覆盖 |
| 2.2 | 匹配管线 | 待实现 — core `_filtering.py` 新增 `match_telescope_targets()` |
| 2.3 | MCP 工具 `get_telescope_targets` | 待实现 |
| 2.4 | 前端对接 | 后续 |

详见 [Phase 2](Phase-2)

### Phase 3：与 SPF 功能融合

- 地点 → 目标串联
- 反向查询（目标 → 适合拍摄的地点）
- 天气 + 月相接入

### Phase 4：专业增强

- 马赛克规划、曝光计算器、多晚规划
- MCP 工具暴露、配置持久化

## 架构决策

详见 [Architecture](Architecture)

5 项全局决策（2026-07-06 更新）：

1. 匹配逻辑放 **stargazing-core** `_filtering.py`，MCP 做工具包装
2. ✅ **已有共享包** — `stargazing-core` 提供 models、catalog、filtering、telescope 配置
3. 可视化用 **Aladin Lite v3**
4. 前端 **地图 ↔ 星图切换**
5. Phase 1 ✅ 已完成

## 技术设计

详见 [Technical Design](Technical-Design)

- 望远镜配置模型 + 派生光学参数计算（已在 core `_telescope.py`，含 23 个预设）
- 匹配算法四阶段管线
- 输出数据模型
- Aladin Lite 计算服务能力分析

## 已就绪的 stargazing-core 能力

| 能力 | 位置 |
|------|------|
| `TelescopeConfig` / `TelescopeOptics` / 23 预设 | `_telescope.py` |
| `DeepSkyCatalog` — 11,025 天体 + 99.3% 角直径 | `_catalog.py` |
| `filter_candidates_by_lst()` — LST 粗筛 | `_filtering.py` |
| `score_deep_sky_objects()` — 高度角/月光评分 | `_filtering.py` |
| `calculate_moon_info()` / `get_moon_altaz()` | `_moon.py` |
| `get_visible_planets()` | `_planets.py` |
| `GeoPoint`, `GeoBounds`, `TimeInfo` | `_geo.py` |
| `CelestialPosition`, `MoonInfo`, `RiseSet`, `VisiblePlanet` | `_celestial_models.py` |
| `PaginatedResult[T]` | `_pagination.py` |
