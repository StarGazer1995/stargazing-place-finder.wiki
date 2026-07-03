# 望远镜天体匹配推荐 — 功能设计 Wiki

> 状态：**Phase 1 方案已确定，Phase 2-4 设计中** | 2026-07-03

## 动机

现有系统能够找到好的观星地点、推荐当晚适合观看的天体（星等/高度角/月光），但推荐都是 **"肉眼/通用"视角** —— 不考虑用户的具体设备。

一台 80mm 折射镜 + APS-C 相机，和一台 14" SCT + 全画幅冷冻相机，适合拍摄的目标完全不同。

**核心问题**：给定我的望远镜/相机配置，今晚在这个地点适合拍哪些天体？

## 实现路线图

### Phase 1：可视化闭环 ← 当前

> 纯前端，零后端改动，约 1 个工作日

- 嵌入 Aladin Lite v3 星图
- 地图 ↔ 星图切换按钮
- 望远镜参数面板 + 设备预设
- FOV 画幅框渲染 + 实时更新

详见 [Phase 1](Phase-1)

### Phase 2：匹配引擎 + 目标推荐

> 匹配引擎在 mcp-stargazing 新增 telescope 工具域

- 天体角直径数据 enrich（混合方案）
- 匹配管线（粗筛 → 设备过滤 → 综合评分）
- MCP 工具 `get_telescope_targets`
- 前端推荐列表 + Aladin catalog 叠加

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

5 项全局决策已确定：
1. 匹配引擎放 **mcp-stargazing** telescope 工具域
2. **不需要**抽共享 pip 包
3. 可视化用 **Aladin Lite v3**
4. 前端 **地图 ↔ 星图切换**
5. Phase 1 纯前端，最大化 Aladin 内置服务

## 技术设计

详见 [Technical Design](Technical-Design)

- 望远镜配置模型 + 派生光学参数计算
- 匹配算法四阶段管线
- 输出数据模型
- Aladin Lite 计算服务能力分析
