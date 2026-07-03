# Architecture

## 决策总结

| # | 决策 | 结论 | 理由 |
|---|------|------|------|
| 1 | 匹配引擎放哪 | **mcp-stargazing** 新增 `telescope` 工具域 | 复用已有天文计算，不产生循环依赖 |
| 2 | 需要抽共享包吗 | **不需要** | telescope tool 直接 import 本地 `celestial.py` |
| 3 | 可视化方案 | **Aladin Lite v3** | 专业星图渲染 + FOV 叠加 + SIMBAD 查询，CDS 长期维护 |
| 4 | 前端交互 | **Leaflet 地图 ↔ Aladin 星图切换按钮** | 不破坏现有页面，语义清晰 |
| 5 | Phase 1 策略 | **纯前端**，最大化 Aladin 内置服务 | 零后端改动，快速验证可视化闭环 |

## 项目边界

```
┌─────────────────────────────────┐
│         mcp-stargazing           │
│                                   │
│  telescope/impl.py ────────────  │  ← 新增 Phase 2
│      │                            │
│      ├── celestial.py            │  ← 已有
│      ├── objects.json            │  ← 已有
│      └── planning/impl.py        │  ← 参考编排模式
│                                   │
│  placefinder.py ──────────────── │  ← 桥接 SPF
└───────────────┬───────────────────┘
                │
┌───────────────▼───────────────────┐
│              SPF                   │
│                                    │
│  地点搜索 / 光污染 / 道路           │  ← 不变
│  Web UI + Aladin Lite 星图面板     │  ← Phase 1 新增
└────────────────────────────────────┘
```

| | SPF | mcp-stargazing |
|---|---|---|
| **做什么** | 地点搜索、光污染、Web UI、Aladin 星图 | 天文计算、匹配推荐、天气、MCP 工具 |
| **Phase 1** | 嵌入 Aladin + 望远镜面板 + FOV 画幅 | 不改动 |
| **Phase 2** | 前端调 MCP API + 渲染推荐结果 | 新增 telescope 工具域 |

## 为什么匹配引擎放 mcp-stargazing

1. 已有全部天文计算（`celestial.py`、`objects.json`、SIMBAD），匹配管线直接 import，零额外依赖
2. MCP 工具天然双用 —— SPF 前端走 HTTP，AI 客户端走 MCP 协议
3. 不产生循环依赖：SPF → mcp-stargazing（调用匹配工具），mcp-stargazing → SPF（placefinder 桥接），方向一致
4. SPF 专注地点 + 可视化，mcp-stargazing 专注天文计算 + 匹配推荐，边界清晰
5. 遵循现有 `planning` 域的组合模式

## Aladin Lite 选型

在 [Aladin Lite v3](https://aladin.cds.unistra.fr/AladinLite/doc/) / [Stellarium Web Engine](https://github.com/Stellarium/stellarium-web-engine) / [AstroMosaic](https://ruuth.xyz/AstroMosaicConfigurationInfo.html) 中选择了 Aladin Lite，理由：

- **FOV Footprint 一等公民** — `addFootprint()` API 直接支持
- **自定义源表叠加** — `addCatalog()` 高亮推荐目标
- **CDS Strasbourg 维护** — ESASky、ESO、ALMA 同款
- **一行 `<script>` 嵌入** — 无需构建工具链
- **DSS2/PanSTARRS 巡天底图** — 真实星空照片
- **内置计算服务** — Sesame 名称解析、SIMBAD 锥形搜索、VizieR 星表查询
