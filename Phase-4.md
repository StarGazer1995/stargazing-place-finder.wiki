# Phase 4：自动拍摄计划 + 马赛克规划 🚧

> **目标**：基于 match_telescope_targets 结果，自动生成当晚的时序拍摄计划 + 大天体拼接网格
> **依赖**：Phase 3 ✅ 完成
> **状态**：拍摄计划 ✅ 完成，马赛克规划 🚧 PR #82 (2026-07-07)

## 核心概念

当前 match_telescope_targets 给出的是"拍什么"——排序后的目标列表。Phase 4 回答两个问题：
- **"什么时候拍"**（拍摄计划）——把目标列表 + 高度角曲线 + 月相窗口转化为一条时间线
- **"怎么拼接"**（马赛克规划）——超大天体自动计算多面板覆盖网格

## 任务总览

| # | 任务 | 仓库 | 状态 | PR |
|---|------|------|------|-----|
| 4.1 | 拍摄计划引擎 | stargazing-core | ✅ 完成 | [#10](https://github.com/StarGazer1995/stargazing-core/pull/10) |
| 4.2 | MCP 工具暴露 | mcp-stargazing | ✅ 完成 | [#48](https://github.com/StarGazer1995/mcp-stargazing/pull/48) |
| 4.3 | SPF 时间线 UI | SPF 前端 | ✅ 完成 | [#81](https://github.com/StarGazer1995/stargazing-place-finder/pull/81) |
| 4.4 | 马赛克规划 | core + SPF | 🚧 PR | core [#11](https://github.com/StarGazer1995/stargazing-core/pull/11), SPF [#82](https://github.com/StarGazer1995/stargazing-place-finder/pull/82) |
| 4.5 | 配置持久化 | SPF 前端 | ⬜ | — |
| 4.6 | 曝光计算器 | core | ⬜ | — |

## 4.1 拍摄计划引擎 ✅

stargazing-core 新增 `generate_shooting_schedule()`（`_shooting_plan.py`）：

- **`np.interp` 线性插值**高度角 → 逐分钟分数表
- **`np.nanargmax`** 逐分钟选最优目标
- **`np.diff`** 合并连续相同目标为 slot
- **月相感知**：月落后延迟拍摄、窄带推荐、暗夜窗口计算

性能：0.92ms → 0.17ms（5.4×）

## 4.3 SPF 前端 ✅

- 望远镜面板 "📋 拍摄计划" 按钮
- 可折叠时间线面板，卡片式 slot（目标名、类型、时段、高度角变化）
- 点击 slot → Aladin 跳转 + 高度角 chart
- 月相影响标注（月落延迟、窄带建议、未分配时间）
- 高度角 chart 增加动态适合度分数曲线（绿色虚线，右侧 Y 轴）

## 4.4 马赛克规划 🚧

### 后端（stargazing-core #11）

- **`_mosaic.py`**：`MosaicPanel`、`MosaicGrid`、`compute_mosaic_grid()`
- 纯计算，无 astropy 依赖，~50µs 算 36 面板
- mosaic 阈值从 1.5× 降到 1.0× FOV 宽度
- 只拆分超出 FOV 的维度（如 M31 199'×71' 在 1°×0.7° FOV 下 = 4 列 × 2 行）

### 前端（SPF #82）

- **`POST /api/telescope/mosaic`** 端点
- 🧩 badge 点击 → 计算拼接网格
- Aladin canvas 叠加蓝色虚线 FOV 矩形 + [row,col] 标签
- 可调重叠率滑块（5-40%），拖动实时重算
- 缩放/平移时矩形跟随重绘
- 面板可折叠，显示 per-panel RA/Dec 坐标

## 后续任务

- 4.5 配置持久化：localStorage 存自定义设备预设
- 4.6 曝光计算器：口径+焦比+表面亮度 → 建议曝光时间和张数
- 3.3 天气：待瓦片问题解决后，在计划中标注云量

## 参见

- [详细设计文档 (SPF repo)](https://github.com/StarGazer1995/stargazing-place-finder/blob/main/docs/telescope_target_matching_design.md)
- [Phase 3](Phase-3)
