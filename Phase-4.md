# Phase 4：自动拍摄计划 ← 当前

> **目标**：基于 match_telescope_targets 结果，自动生成当晚的时序拍摄计划
> **依赖**：Phase 3 ✅ 完成（3.1 + 3.4 已实现）
> **状态**：设计中 (2026-07-06)

## 核心概念

当前 match_telescope_targets 给出的是"拍什么"——排序后的目标列表。自动拍摄计划回答"什么时候拍"——把目标列表 + 高度角曲线 + 月相窗口转化为一条时间线。

## 任务总览

| # | 任务 | 仓库 | 估时 | 优先级 |
|---|------|------|------|--------|
| 4.1 | 拍摄计划引擎 | stargazing-core | ~4h | P0 |
| 4.2 | MCP 工具暴露 | mcp-stargazing | ~1h | P0 |
| 4.3 | SPF 时间线 UI | SPF 前端 | ~4h | P0 |
| 4.4 | 马赛克规划 | core + SPF | ~6h | P1 |
| 4.5 | 配置持久化 | SPF 前端 | ~1h | P1 |
| 4.6 | 曝光计算器 | core | ~3h | P2 |

## 4.1 拍摄计划引擎

在 stargazing-core 新增 `generate_shooting_schedule()` 函数：

- **时间分配**：从每个目标的 `altitude_curve` 提取 >25° 的连续时间段作为自然窗口
- **月亮处理**：月落后开始拍，或整晚不下时标注"只能窄带"
- **堆叠排序**：按 dawn_altitude 升序堆叠 slot，超出暗夜窗口的自动裁减
- **备注生成**：中天时刻、接近月亮警告、马赛克推荐、滤镜建议

返回 `ShootingPlan`（含 `slots: list[ShootingSlot]`、moon_delay、total_dark_hours 等）。

## 4.2 MCP 工具

新增 `get_shooting_plan` 工具：
- 内部调用 `match_telescope_targets` → `generate_shooting_schedule`
- 一次请求返回 targets + moon + plan

## 4.3 SPF 前端

- 望远镜面板新增 "📋 拍摄计划" 按钮
- 时间线 UI：卡片式 slot，宽度按时长比例，显示起止时间、目标信息、高度角变化
- 月相影响清晰标注（月落等待、窄带建议）
- 点击每个 slot 可查看目标详情 + 高度角 chart

## 后续任务

- 4.4 马赛克规划：超大天体自动算拼接网格，计划中标记 🧩
- 4.5 配置持久化：localStorage 存自定义设备预设
- 4.6 曝光计算器：计划中显示建议曝光时间和张数
- 3.3 天气：待瓦片问题解决后，在计划中标注云量

## 参见

- [详细设计文档 (SPF repo)](https://github.com/StarGazer1995/stargazing-place-finder/blob/main/docs/telescope_target_matching_design.md)
