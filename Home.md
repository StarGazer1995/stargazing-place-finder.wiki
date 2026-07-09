# 望远镜天体匹配推荐 — 功能设计 Wiki

> 状态：**Phase 1 ✅  Phase 2 ✅  Phase 3 ✅  Phase 4 ✅  Phase 5 📋** | 2026-07-09

## 动机

现有系统能够找到好的观星地点、推荐当晚适合观看的天体，但推荐都是 **"肉眼/通用"视角** —— 不考虑用户的具体设备。

**核心问题**：给定我的望远镜/相机配置，今晚在这个地点适合拍哪些天体？什么时候拍？需要拼接吗？

## 实现路线图

### Phase 1：可视化闭环 ✅

> 纯前端，零后端改动

- 嵌入 Aladin Lite v3 星图
- 地图 ↔ 星图切换按钮
- 望远镜参数面板 + 设备预设
- FOV 画幅框渲染 + 实时更新

详见 [Phase 1](Phase-1)

### Phase 2：匹配引擎 + 目标推荐 ✅

> 匹配逻辑在 stargazing-core，MCP 做工具包装，SPF 前端展示

| # | 任务 | 状态 |
|---|------|------|
| 2.1 | 天体角直径数据 enrich | ✅ 10,859 天体，99.3% 覆盖 |
| 2.2 | 匹配管线 | ✅ `match_telescope_targets()`（97× 性能优化） |
| 2.3 | MCP 工具 | ✅ `get_telescope_targets` |
| 2.4 | 前端对接 | ✅ Aladin 叠加 + 推荐列表 + 卡片跳转 |
| 2.5 | 表面亮度计算 | ✅ 椭圆面积公式 |

详见 [Phase 2](Phase-2)

### Phase 3：与 SPF 功能融合 ✅

> 打通"找地点"和"找目标"两个核心流程

| # | 任务 | 状态 |
|---|------|------|
| 3.1 | 地点 → 目标串联 | ✅ 三种 popup "🔭 在此拍摄" 按钮 |
| 3.2 | ~~反向查询~~ | ❌ 砍掉 |
| 3.3 | 天气服务下沉 + 展示 | ⏸️ Pending（等天气瓦片） |
| 3.4 | 月相叠加 | ✅ 月相卡片 + 月亮高度角曲线 |

详见 [Phase 3](Phase-3)

### Phase 4：拍摄计划 + 马赛克规划 ✅

> 单晚拍摄排程 + 大天体拼接网格

| # | 任务 | 状态 | PR |
|---|------|------|-----|
| 4.1 | 拍摄计划引擎 | ✅ | core [#10](https://github.com/StarGazer1995/stargazing-core/pull/10) |
| 4.2 | MCP 工具 | ✅ | mcp-stargazing |
| 4.3 | SPF 计划 UI | ✅ | SPF [#81](https://github.com/StarGazer1995/stargazing-place-finder/pull/81) |
| 4.4 | 马赛克规划 | ✅ | core [#11](https://github.com/StarGazer1995/stargazing-core/pull/11), SPF [#82](https://github.com/StarGazer1995/stargazing-place-finder/pull/82) |
| 4.5 | 配置持久化 | ⬜ | — |
| 4.6 | 曝光计算器 | ⬜ | — |

详见 [Phase 4](Phase-4)

### Phase 5：天气云量瓦片叠加 📋

> 后端代理渲染 Open-Meteo 天气数据 → Leaflet 图层

| # | 任务 | 位置 | 状态 |
|---|------|------|------|
| 5.1 | 新增 `_weather.py`：OmWeatherReader + 渲染 + 缓存 | **stargazing-core** | ⬜ |
| 5.2 | 新增 `/api/weather/tiles/{z}/{x}/{y}.png` 路由 | SPF | ⬜ |
| 5.3 | 前端云量图层 + 图层切换控件 | SPF | ⬜ |
| 5.4 | MCP 工具 `get_spatial_weather_data` | mcp-stargazing | ⬜ |
| 5.5 | 云量数据融入 `get_best_stargazing_plan` | mcp-stargazing | ⬜ |

详见 [Phase 5](Phase-5-Weather-Tiles)

## 相关 PR

| 项目 | PR | 状态 |
|------|-----|------|
| stargazing-core#10 | 匹配管线 97× 性能优化 | ✅ merged |
| stargazing-core#11 | 马赛克网格计算 | ✅ merged |
| mcp-stargazing#47 | 适配 core 月相返回结构 | ✅ merged |
| mcp-stargazing#48 | get_shooting_plan MCP 工具 | ✅ merged |
| SPF#77 | 望远镜前端集成 | ✅ merged |
| SPF#80 | Phase 3.1 + 3.4 前端 | ✅ merged |
| SPF#81 | Phase 4 拍摄计划 UI | ✅ merged |
| SPF#82 | Phase 4 马赛克规划 UI | ✅ merged |
