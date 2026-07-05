# Phase 1：可视化闭环 ✅ 已完成

> **状态：已完成** | 2026-07-03
> **原则**：纯前端，零后端改动
> **产出**：SPF 页面可切换至望远镜模式，显示 DSS2 星图 + 设备画幅框

## 实际实现

| # | 任务 | 状态 |
|---|------|------|
| 1.1 | 嵌入 Aladin Lite v3 | ✅ 动态懒加载（首次点击望远镜模式才加载 ~500KB CDN 脚本） |
| 1.2 | 地图 ↔ 星图切换 | ✅ 右上角按钮组：区域分析 / 望远镜 / 语言 |
| 1.3 | 望远镜参数面板 | ✅ 可折叠面板，预设 + 手动输入，右上角不遮挡搜索栏 |
| 1.4 | FOV 画幅框渲染 | ✅ Canvas 叠加层 + `world2pix()` 转换，蓝色半透明矩形 + 角标 + 中心十字 |
| 1.5 | 画幅实时更新 | ✅ DOM 事件（pointerup/wheel/touchend）触发 redraw |
| 1.6 | 边界处理 & 打磨 | ✅ 折叠面板、FOV 显隐开关、地图面板自动隐藏、搜索栏统一复用 |

**涉及文件**：
- `src/source/template.html` — Aladin 容器、面板 DOM、右上角按钮组
- `src/source/assets/css/styles.css` — 星图/面板/按钮/折叠样式 + 响应式
- `src/source/assets/js/app.js` — 懒加载 Aladin、Canvas FOV 渲染、模式切换、面板交互

## 与原始计划的差异

| 原始计划 | 实际实现 | 原因 |
|----------|---------|------|
| 页面加载时引入 Aladin | 首次点击才动态加载 | 减少页面初始加载时间（~500KB → 0） |
| Aladin `graphicOverlay` API 画框 | Canvas 叠加层 + `world2pix()` | Aladin v3 overlay API 不可靠 |
| 独立 Aladin 搜索框 | 复用地图搜索栏 | 统一 UX，不遮挡 |
| 固定显示所有面板 | 望远镜模式自动隐藏地图面板 | 清洁星图视图 |

## 关键设计决策

- **懒加载**：Aladin 脚本通过 `loadAladinScript()` 动态插入，返回 Promise
- **Canvas 渲染**：透明 Canvas 覆盖在 Aladin 上方（`pointer-events: none`），用 `aladin.world2pix()` 转换天球坐标到屏幕坐标
- **FOV 计算**：`FOV = 2 × atan(sensor / (2 × focal))`，含 cos(dec) 赤经收敛修正
- **搜索路由**：搜索栏在望远镜模式下调用 `aladin.gotoObject()`，地图模式下调用 Nominatim

## 设备预设

| 预设 | 焦距 | 传感器 | FOV |
|------|------|--------|-----|
| Seestar S50 | 250mm | 7.6×5.7mm | 1.7°×1.3° |
| RedCat51 + ASI2600 | 250mm | 23.5×15.7mm | 5.4°×3.6° |
| 全画幅 + 200mm | 200mm | 36×24mm | 10.3°×6.9° |
| 14" SCT + 减焦 | 2500mm | 23.5×15.7mm | 0.5°×0.4° |
