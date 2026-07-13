# 项目管理面板 — Stargazing 项目族

> **最后更新**: 2026-07-13 · 状态图例: ✅ 完成 ⬜ 待开始 🔵 进行中 ⏸️ 暂停 ❌ 砍掉
>
> 📋 **Notion 任务看板**: [打开 Notion](https://app.notion.com/p/39ab3b0281c481e684d0dbc5ecd41805) — 76 个任务，含 Kanban/Table 视图

---

## 项目全景

```
┌─────────────────────────────────────────────────────────────────┐
│                    Stargazing 项目族                             │
├───────────────┬────────────────────┬──────────────────────────────┤
│ stargazing-   │ stargazing-place-  │ mcp-stargazing              │
│ core          │ finder (SPF)       │                             │
│───────────────│────────────────────│──────────────────────────────│
│ PyPI 共享库    │ GIS 分析 + Web 前端 │ MCP 协议服务层               │
│ v0.4.0        │ v0.8.0             │ v0.8.1                      │
│ Python 3.9+   │ Python 3.9-3.12    │ Python 3.13+                │
│───────────────│────────────────────│──────────────────────────────│
│ 数据模型       │ 光污染分析          │ 15 个 MCP 工具              │
│ 枚举/常量      │ 道路连通性          │ FastMCP 包装               │
│ 工具函数       │ 山峰查找器          │ 多协议支持                  │
│               │ 观星分析器          │                             │
│               │ FastAPI + Leaflet   │                             │
└───────────────┴────────────────────┴──────────────────────────────┘
```

---

## 一、stargazing-core（共享基础层）

> 🔗 [GitHub](https://github.com/StarGazer1995/stargazing-core) · PyPI: `stargazing-core` · 版本: **0.4.0**

### 模块清单

| 模块 | 文件 | 状态 | 说明 |
|------|------|------|------|
| 天体目录 | `_catalog.py` | ✅ | 10,859 个 Messier/NGC 天体，角直径数据 99.3% 覆盖 |
| 天体坐标 | `_coord.py` | ✅ | 坐标转换、岁差、自行 |
| 天体模型 | `_celestial_models.py` | ✅ | CelestialObject, TelescopeTarget 等 Pydantic 模型 |
| 时间网格 | `_timegrid.py` | ✅ | NightTimeGrid 夜间观测窗口计算 |
| 行星计算 | `_planets.py` | ✅ | 太阳系行星位置（通过 Astropy） |
| 月相 | `_moon.py` | ✅ | 月相、月亮高度角、光照率 |
| 星座 | `_constellation.py` | ✅ | 星座边界/中心点数据 |
| 天气数据 | `_weather.py` | ✅ | Open-Meteo 云量读取 + 瓦片渲染 |
| 地理模型 | `_geo.py` | ✅ | GeoPoint, GeoBounds 等基础地理类型 |
| 望远镜匹配 | `_telescope.py` | ✅ | `match_telescope_targets()` 97× 性能优化 |
| 拍摄计划 | `_shooting_plan.py` | ✅ | 单晚拍摄排程引擎 |
| 马赛克网格 | `_mosaic.py` | ✅ | 大天体 FOV 拼接网格计算 |
| 过滤筛选 | `_filtering.py` | ✅ | 天体过滤（类型、亮度、高度角） |
| 分页模型 | `_pagination.py` | ✅ | 通用分页容器 |
| 公共 API | `public_api.py` | ✅ | 统一导出入口 |

### 待办

| # | 任务 | 优先级 | 状态 |
|---|------|--------|------|
| C-1 | `_weather.py:302` TODO — 合并 valid computation 到 normalisers | 低 | ⬜ |
| C-2 | `_catalog.py` 角直径数据后续 batch 补充剩余 0.7% 天体 | 低 | ⬜ |

---

## 二、stargazing-place-finder（分析 + Web 层）

> 🔗 [GitHub](https://github.com/StarGazer1995/stargazing-place-finder) · PyPI: `stargazing-place-finder` · 版本: **0.8.0**

### 后端模块

| 模块 | 路径 | 状态 | 说明 |
|------|------|------|------|
| 光污染分析器 | `light_pollution/` | ✅ | VIIRS DNB 2025 GeoTIFF 读取、Bortle 分级、SQM 计算 |
| 道路连通性 | `road_connectivity/` | ✅ | 道路网络可达性评分（PostGIS + Overpass 双后端） |
| 观星分析器 | `stargazing_analyzer/` | ✅ | 主编排器：综合光污染+道路+地形评分 |
| 山峰查找器 | `mountain_peak/` | ✅ | 山峰/观象台/观景点数据库查询 |
| GIS 服务 | `gis_service/` | ✅ | 高程查询、地理编码等 GIS 后端服务 |
| 缓存层 | `cache/` | ✅ | GisQueryCache + RoadAccessInfoCache（内存+磁盘） |
| 数据模型 | `models/` | ✅ | Location, AnalysisResult 等 Pydantic v2 模型 |
| 工具函数 | `utils/` | ✅ | KML 解析、地图生成器、坐标工具 |

### FastAPI Server (`src/server/`)

| 路由文件 | API 端点 | 状态 | 说明 |
|----------|----------|------|------|
| `routes/health.py` | `GET /api/health` | ✅ | 健康检查 |
| `routes/pollution.py` | `GET /api/light_pollution` | ✅ | 光污染点查询 |
|  | `GET /api/coordinate_analysis` | ✅ | 坐标分析 |
| `routes/stargazing.py` | `POST /api/analyze_stargazing_area` | ✅ | 观星区域分析 |
| `routes/telescope.py` | `POST /api/telescope/targets` | ✅ | 望远镜目标匹配 |
|  | `POST /api/telescope/shooting_plan` | ✅ | 拍摄计划生成 |
|  | `POST /api/telescope/mosaic` | ✅ | 马赛克拼接网格 |
| `routes/tiles.py` | `GET /api/light_pollution/tiles/{z}/{x}/{y}.png` | ✅ | 光污染 Tile |
| `routes/weather_tiles.py` | `GET /api/weather/tiles/{z}/{x}/{y}.png` | ✅ | 天气云量 Tile |
| `tile_renderer.py` | Tile 渲染引擎 | ✅ | PNG 瓦片生成 |

### 前端 (`src/source/`)

| 文件 | 行数 | 状态 | 说明 |
|------|------|------|------|
| `template.html` | 234 | ✅ | SPA 入口 |
| `assets/js/app.js` | 3,293 | 🔵 待重构 | **单文件巨石 — 所有业务逻辑** |
| `assets/css/styles.css` | 2,049 | 🔵 待重构 | **单文件 — 全部样式** |

前端功能子模块（目前全部在 app.js 内）：

| 功能 | 状态 | 行数(估) | 重构后目标文件 |
|------|------|----------|----------------|
| 多语言 i18n | ✅ | ~180 | `core/i18n.js` |
| 地图核心 + 图层 | ✅ | ~400 | `map/` |
| 光污染热力图 + Tile | ✅ | ~250 | `map/layers.js` |
| 地名搜索 | ✅ | ~180 | `map/controls.js` |
| 位置信息面板 | ✅ | ~200 | `panels/info-panel.js` |
| 统计面板 | ✅ | ~200 | `panels/stats-panel.js` |
| Bortle 图例 | ✅ | ~80 | `panels/legend.js` |
| 观星区域分析 | ✅ | ~400 | `features/stargazing/` |
| 望远镜模式 | ✅ | ~500 | `features/telescope/` |
| 马赛克拼接 | ✅ | ~400 | `features/mosaic/` |
| 天气云量图层 | ✅ | ~250 | `features/weather/` |
| 初始化/工具 | ✅ | ~250 | `main.js` + `utils/` |

### 待办（SPF 后端 + 前端）

| # | 任务 | 优先级 | 状态 |
|---|------|--------|------|
| S-1 | 🔴 **前端重构 Phase 1**：模块化 + Vite | 🔴 最高 | ⬜ → 详见 [前端重构计划](Frontend-Refactoring-Plan) |
| S-2 | 🔴 **前端重构 Phase 2**：状态管理 + 测试 | 🔴 高 | ⬜ |
| S-3 | 🟡 前端重构 Phase 3：质量提升 | 🟡 中 | ⬜ |
| S-4 | 删除 `styled_map_output/` 重复文件 | 🟡 中 | ⬜ |
| S-5 | `LightPollutionAnalyzer` 缓存线程安全 | 🟡 中 | ⬜ |
| S-6 | 气象服务下沉到 SPF 后端（目前天气数据来自 core） | 🟢 低 | ⬜ |
| S-7 | 配置持久化（望远镜参数保存） | 🟢 低 | ⬜ (Phase 4.5) |
| S-8 | 曝光计算器 | 🟢 低 | ⬜ (Phase 4.6) |

---

## 三、mcp-stargazing（MCP 服务层）

> 🔗 [GitHub](https://github.com/StarGazer1995/mcp-stargazing) · PyPI: `mcp-stargazing` · 版本: **0.8.1**

### 15 个 MCP 工具清单

| # | 工具名 | 域 | 文件 | 类型 | 状态 |
|---|--------|-----|------|------|------|
| 1 | `get_celestial_positions` | celestial | `functions/celestial/impl.py` | async | ✅ |
| 2 | `get_rise_set_times` | celestial | 同上 | async | ✅ |
| 3 | `get_moon_info` | celestial | 同上 | async | ✅ |
| 4 | `get_visible_planets` | celestial | 同上 | async | ✅ |
| 5 | `get_constellation_info` | celestial | 同上 | async | ✅ |
| 6 | `get_nightly_forecast` | celestial | 同上 | async | ✅ |
| 7 | `get_telescope_targets` | telescope | `functions/telescope/impl.py` | async | ✅ |
| 8 | `get_shooting_plan` | telescope | 同上 | async | ✅ |
| 9 | `get_weather_by_name` | weather | `functions/weather/impl.py` | sync | ✅ |
| 10 | `get_weather_by_position` | weather | 同上 | sync | ✅ |
| 11 | `light_pollution_map` | places | `functions/places/impl.py` | async | ✅ |
| 12 | `analysis_area` | places | 同上 | async | ✅ |
| 13 | `get_best_stargazing_plan` | planning | `functions/planning/impl.py` | async | ✅ |
| 14 | `get_local_datetime_info` | time | `functions/time/impl.py` | sync | ✅ |
| 15 | `get_tool_catalog` | metadata | `functions/metadata/impl.py` | sync | ✅ |

### 核心层

| 模块 | 文件 | 状态 | 说明 |
|------|------|------|------|
| 天文计算 | `celestial.py` | ✅ | Astropy AltAz、出落时间、月相、行星、SIMBAD |
| SPF 桥接 | `placefinder.py` | ✅ | 包装 stargazing-place-finder 公共 API |
| 响应封装 | `response.py` | ✅ | `format_response()` / `format_error()` / MCPError |
| 缓存 | `cache.py` | ✅ | AnalysisCache TTL 内存缓存 |
| 重试 | `retry.py` | ✅ | `retry_on_failure` 装饰器（指数退避） |
| 坐标验证 | `utils.py` | ✅ | 坐标解析、时间标准化 |
| 路径管理 | `paths.py` | ✅ | SPF 导入路径解析 |
| 天气客户端 | `qweather_interaction.py` | ✅ | QWeather JWT+API-KEY 认证 |
| 数据模型 | `schemas/` (10 文件) | ✅ | Pydantic v2 请求/响应模型 |
| 天气聚合 | `weather/service.py` | ✅ | open-meteo → qweather → wttr 级联 |
| 地理编码 | `weather/geocoding.py` | ✅ | Amap → Photon → Nominatim 级联 |
| 天气提供商 | `weather/providers/` (3) | ✅ | open_meteo, qweather, wttr |

### 待办（MCP）

| # | 任务 | 优先级 | 状态 |
|---|------|--------|------|
| M-1 | 天气 provider 代码重复 — 抽象公共基类 | 🟡 中 | ⬜ |
| M-2 | `qweather_interaction.py` 关注点分离（auth/http/error） | 🟡 中 | ⬜ |
| M-3 | 添加可观测性（结构化日志/指标） | 🟢 低 | ⬜ |
| M-4 | 望远镜工具绕过坐标验证 — 补 `validate_coordinates` | 🟡 中 | ⬜ |
| M-5 | `AnalysisCache` 线程安全（加锁） | 🟡 中 | ⬜ |
| M-6 | SPF 桥接 `paths.py` sys.path 操作的长期修复 | 🟢 低 | ⬜ |

---

## 四、跨仓库依赖矩阵

```
任务类型              stargazing-core     stargazing-place-finder    mcp-stargazing
──────────────────────────────────────────────────────────────────────────────────
数据模型新增          ★ 修改              ★ 适配                    ★ 适配（如需要）
API 端点新增          不涉及              ★ 新增路由                ★ 注册工具
前端功能              不涉及              ★ 主开发                  ★ 工具包装（可选）
Bug 修复              ★ 看位置            ★ 看位置                  ★ 看位置
性能优化              ★ 看位置            ★ 看位置                  ★ 看位置
```

### 当前跨仓库关联分支

| 主题 | Core 分支 | SPF 分支 | MCP 分支 | 状态 |
|------|-----------|----------|----------|------|
| 天气瓦片叠加 | — | `feature/weather-tile-overlay` | — | 🔵 开发中 |
| FOV 旋转 | — | `feat/fov-rotation` | — | ⬜ 未合并 |
| 马赛克规划 | (已合并 main) | `feat/mosaic-planning` | — | ⬜ 未合并 |
| Phase 3 地点→目标 | — | `feat/phase3-1-location-to-target` | — | ⬜ 未合并 |
| Phase 3 月相 | — | `feat/phase3-4-moon-phase` | — | ⬜ 未合并 |
| Phase 4 拍摄计划 | — | `feat/phase4-shooting-plan` | — | ⬜ 未合并 |
| 重构 GeoPoint | — | `refactor/migrate-to-geopoint` | — | ⬜ 未合并 |
| PyPI core 依赖 | — | `chore/pypi-core-deps` | — | ⬜ 未合并 |

> ⚠️ SPF 有 10 个未合并分支 — 建议清理已完成或已放弃的分支。

---

## 五、前端重构任务板

> 完整计划: [前端重构计划](Frontend-Refactoring-Plan)  
> 📋 **Notion 看板**: 所有任务已在 [Notion 数据库](https://app.notion.com/p/39ab3b0281c481e684d0dbc5ecd41805) 中，按 `Status` 分组即可看到 Kanban 视图。

### Phase 1: 模块化 + Vite（3-5 天）🔴 最高优先级 — 15 任务 🔜 Todo

| # | 任务 | 负责仓库 | 状态 |
|---|------|----------|------|
| F-1.1 | 创建 `src/source/package.json`，npm 管理 Leaflet 依赖 | SPF | ⬜ |
| F-1.2 | 配置 Vite（dev server + build） | SPF | ⬜ |
| F-1.3 | 拆分 `app.js` → `core/i18n.js` | SPF | ⬜ |
| F-1.4 | 拆分 `app.js` → `core/api.js` | SPF | ⬜ |
| F-1.5 | 拆分 `app.js` → `map/` (实例、图层、标记、控件) | SPF | ⬜ |
| F-1.6 | 拆分 `app.js` → `panels/` (信息、统计、图例、结果) | SPF | ⬜ |
| F-1.7 | 拆分 `app.js` → `features/stargazing/` | SPF | ⬜ |
| F-1.8 | 拆分 `app.js` → `features/telescope/` | SPF | ⬜ |
| F-1.9 | 拆分 `app.js` → `features/mosaic/` | SPF | ⬜ |
| F-1.10 | 拆分 `app.js` → `features/weather/` | SPF | ⬜ |
| F-1.11 | 拆分 `app.js` → `utils/` + `main.js` | SPF | ⬜ |
| F-1.12 | CSS Variables 提取 | SPF | ⬜ |
| F-1.13 | FastAPI `main.py` 适配新构建路径 | SPF | ⬜ |
| F-1.14 | 删除 `styled_map_output/` 重复文件 | SPF | ⬜ |
| F-1.15 | 全功能手动回归测试 | SPF | ⬜ |

### Phase 2: 状态管理 + 测试（3-4 天）

| # | 任务 | 负责仓库 | 状态 |
|---|------|----------|------|
| F-2.1 | 实现 `core/state.js`（Proxy 响应式 Store） | SPF | ⬜ |
| F-2.2 | 实现 `core/events.js`（事件总线） | SPF | ⬜ |
| F-2.3 | 业务逻辑与 DOM 分离重构 | SPF | ⬜ |
| F-2.4 | `mosaic/grid-calc.js` 纯函数提取 + 测试 | SPF | ⬜ |
| F-2.5 | `telescope/target-matcher.js` 测试 | SPF | ⬜ |
| F-2.6 | `core/api.js` 测试 | SPF | ⬜ |
| F-2.7 | `core/i18n.js` 测试 | SPF | ⬜ |
| F-2.8 | CSS 按组件拆分 | SPF | ⬜ |

### Phase 3: 质量提升（2-3 天）

| # | 任务 | 负责仓库 | 状态 |
|---|------|----------|------|
| F-3.1 | API 错误处理统一 + UI 提示 | SPF | ⬜ |
| F-3.2 | Lighthouse 性能优化（图片懒加载、防抖节流） | SPF | ⬜ |
| F-3.3 | 无障碍增强（键盘导航、焦点管理） | SPF | ⬜ |
| F-3.4 | CI 集成前端 test + lint | SPF | ⬜ |
| F-3.5 | SRI hash + CDN 回退策略 | SPF | ⬜ |

---

## 六、技术债务总览

按优先级排列的跨仓库技术债务清单：

| # | 债务项 | 仓库 | 优先级 | 影响 |
|---|--------|------|--------|------|
| TD-1 | `app.js` 3,293 行单文件巨石 | SPF | 🔴 最高 | 阻碍迭代，每次加功能都是风险 |
| TD-2 | 前端零测试覆盖 | SPF | 🔴 最高 | 回归全靠手动 |
| TD-3 | SPF 10 个未合并分支 | SPF | 🟡 中 | 分支腐烂，可能丢失工作 |
| TD-4 | 天气 provider 代码重复 ~60% | MCP | 🟡 中 | 加第四个 provider 需全量复制 |
| TD-5 | 全局缓存非线程安全 | MCP + SPF | 🟡 中 | 并发场景数据竞态 |
| TD-6 | `paths.py` sys.path 操作 | MCP | 🟢 低 | SPF 包结构变化时崩溃 |
| TD-7 | 无结构化日志/可观测性 | MCP | 🟢 低 | 生产排查困难 |
| TD-8 | 重复前端文件 `styled_map_output/` | SPF | 🟡 中 | 混淆、维护两份 |
| TD-9 | 望远镜工具跳过坐标校验 | MCP | 🟡 中 | 错误类型不一致 |
| TD-10 | CSS 硬编码颜色/间距无变量 | SPF | 🟢 低 | 改主题需全量搜索替换 |

---

## 七、发布日历

| 版本 | 仓库 | 内容 | 状态 |
|------|------|------|------|
| core 0.4.0 | stargazing-core | 天体目录 + 匹配引擎 + 拍摄计划 + 马赛克 | ✅ 已发布 |
| SPF 0.8.0 | stargazing-place-finder | FastAPI 迁移 + Phase 1-4 前端 + 天气瓦片 | ✅ 已发布 |
| MCP 0.8.1 | mcp-stargazing | 适配 SPF 0.8.0 + 修复 smoke test | ✅ 已发布 |
| — | — | **下一批** | — |
| SPF 0.9.0 | stargazing-place-finder | 前端重构 Phase 1 | 📋 计划中 |
| SPF 0.10.0 | stargazing-place-finder | 前端重构 Phase 2 | 📋 计划中 |
| MCP 0.9.0 | mcp-stargazing | 技术债务清理（M-1 ~ M-6） | 📋 待排期 |

---

## 八、如何参与

### 开发环境一键启动

```bash
# Clone 三个仓库
cd ~/workspace
git clone git@github.com:StarGazer1995/stargazing-core.git
git clone git@github.com:StarGazer1995/stargazing-place-finder.git
git clone git@github.com:StarGazer1995/mcp-stargazing.git

# 安装依赖
cd stargazing-core && uv sync
cd ../stargazing-place-finder && uv sync
cd ../mcp-stargazing && uv sync

# 打开 VS Code 工作区
cd stargazing-core
code mcp-stargazing.code-workspace

# 启动 SPF 后端 + 前端开发服务器
cd ../stargazing-place-finder
uv run uvicorn server.main:app --host 0.0.0.0 --port 5001 --reload

# 启动 MCP 服务
cd ../mcp-stargazing
uv run python -m src.main --mode shttp --port 3001 --path /shttp
```

### 项目管理工具

```bash
# gita 统一管理
pip install gita
cd ~/workspace && gita init
gita add stargazing-core stargazing-place-finder mcp-stargazing
gita ll  # 一览所有仓库状态

# 跨仓库命令
repo-sync branch feat/my-feature   # 三个仓库创建同名分支
repo-sync status                   # 全局状态
repo-sync exec "uv run pytest"     # 全部测试
```

详见 [多仓库管理方案](Multi-Repo-Management)

---

## 九、Wiki 导航

| 页面 | 内容 |
|------|------|
| [Home](Home) | 望远镜天体匹配功能设计 |
| [Architecture](Architecture) | 架构决策记录 |
| [Phase 1](Phase-1) ~ [Phase 5](Phase-5-Weather-Tiles) | 各阶段实现详情 |
| [Technical-Design](Technical-Design) | 技术设计文档 |
| [Frontend-Refactoring-Plan](Frontend-Refactoring-Plan) | 前端重构详细计划 |
| [Multi-Repo-Management](Multi-Repo-Management) | 多仓库管理工具方案 |
| [Project-Dashboard](Project-Dashboard) | 👈 本页 — 项目管理总面板 |

## 十、Notion 数据库

🔗 **[Stargazing 项目任务板](https://app.notion.com/p/39ab3b0281c481e684d0dbc5ecd41805)** — 76 个任务

| 视图 | 说明 |
|------|------|
| **Board (Kanban)** | 按 `Status` 分组：Done / In Progress / Todo / Backlog |
| **Table** | 按 `Repository` 或 `Phase` 过滤，全字段可见 |
| **Calendar** | 按截止日期排期（需要给任务加 Date 属性） |

> 💡 在 Notion 桌面端打开，用 `Cmd/Ctrl + P` 快速搜索 "Stargazing 项目任务板"
