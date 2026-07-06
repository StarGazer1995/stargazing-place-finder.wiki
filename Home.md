# 望远镜天体匹配推荐 — 功能设计 Wiki

> 状态：**Phase 1 ✅  Phase 2 ✅  Phase 3 ← 当前** | 2026-07-06

## 动机

现有系统能够找到好的观星地点、推荐当晚适合观看的天体，但推荐都是 **"肉眼/通用"视角** —— 不考虑用户的具体设备。

**核心问题**：给定我的望远镜/相机配置，今晚在这个地点适合拍哪些天体？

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
| 2.1 | 天体角直径数据 enrich | ✅ — 10,859 天体，99.3% 覆盖 |
| 2.2 | 匹配管线 | ✅ — core `_filtering.py`：`match_telescope_targets()` |
| 2.3 | MCP 工具 | ✅ — `get_telescope_targets` |
| 2.4 | 前端对接 | ✅ — Aladin 叠加 + 推荐列表 + 卡片跳转 |
| 2.5 | 表面亮度计算 | ✅ — 椭圆面积公式 |

详见 [Phase 2](Phase-2)

### Phase 3：与 SPF 功能融合 ← 当前

> 打通"找地点"和"找目标"两个核心流程 | 方案已定

| # | 任务 | 状态 |
|---|------|------|
| 3.1 | 地点 → 目标串联（分析结果→一键匹配） | ✅ 方案已定 |
| 3.2 | ~~反向查询~~ | ❌ 砍掉 |
| 3.3 | 天气服务下沉 + 展示 | ⏸️ Pending |
| 3.4 | 月相叠加（辅助判断拍摄窗口） | ✅ 方案已定 |

详见 [Phase 3](Phase-3)

### Phase 4：专业增强

- 马赛克规划、曝光计算器、多晚规划、配置持久化

## 相关 PR

| 项目 | PR | 状态 |
|------|-----|------|
| stargazing-core#4 | 匹配管线 | ✅ merged |
| stargazing-core#6 | catalog RA 修复 | ✅ merged |
| stargazing-core#7 | dusk/dawn 时间基准改进 | ✅ merged |
| mcp-stargazing#44 | MCP 工具 | ✅ merged |
| mcp-stargazing#45 | catalog RA fix | ✅ merged |
| mcp-stargazing#46 | 移除 .code-workspace 跟踪 | ✅ merged |
| SPF#77 | 前端集成 | ✅ merged |
