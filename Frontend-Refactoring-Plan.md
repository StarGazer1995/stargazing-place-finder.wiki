# 前端重构计划

> **状态**: Draft · **日期**: 2026-07-13  
> 📋 **Notion 任务看板**: [Phase 1 的 15 个任务](https://app.notion.com/p/39ab3b0281c481e684d0dbc5ecd41805) 已在 Notion 中追踪 — 筛选 `Phase = Phase 1: 模块化+Vite`  
> 完整版参见: [`docs/frontend_refactoring_plan.md`](https://github.com/StarGazer1995/stargazing-place-finder/blob/main/docs/frontend_refactoring_plan.md)

## 为什么需要重构？

当前前端是 **单一 `app.js` 文件（3,293 行）** + **单一 `styles.css`（2,049 行）** + **一个 HTML 模板**，使用 Vanilla JS + Leaflet。从 Phase 1 做到 Phase 5，所有功能不断往同一个文件末尾追加，已经到了不拆分就越来越危险的程度。

### 核心痛点

| 问题 | 严重度 | 表现 |
|------|--------|------|
| 单文件巨石 | 🔴 严重 | 3,293 行 JS 全在全局作用域，变量命名开始冲突 |
| 零模块化 | 🔴 严重 | 无 `import`/`export`，函数间隐式依赖全局状态 |
| DOM 操作散乱 | 🔴 严重 | 状态散落在全局变量、DOM 属性、闭包缓存三处 |
| 零测试 | 🔴 严重 | 前端完全无自动化测试，回归全靠手动 |
| CDN 依赖无锁 | 🟡 中等 | unpkg 直引，无版本锁定，无 SRI 校验 |
| 双份前端文件 | 🟡 中等 | `src/source/` 与 `styled_map_output/` 内容不同 |

## 重构策略：渐进式模块化，不引入重型框架

### 为什么不用 React/Vue？

这个应用是 **以 Leaflet 地图为核心的 GIS 工具**，不是典型的 CRUD 应用。Leaflet 是命令式 API，与 React/Vue 的声明式范式天然冲突。在 5,500 行代码的规模引入 React 是杀鸡用牛刀。

### 选型方案

| 需求 | 选择 | 理由 |
|------|------|------|
| 模块打包 | **Vite** | 零配置 Vanilla JS 支持，HMR 开发服务器 |
| CSS 增强 | **CSS Variables** | 原生支持，不必引入预处理器 |
| 状态管理 | **EventEmitter + Proxy**（手写） | 30 行代码，不引入库 |
| 测试框架 | **Vitest** | 与 Vite 共享配置 |
| 包管理 | **npm** | 锁定前端依赖版本 |
| 备选轻量库 | **Alpine.js**（Phase 2 评估） | 15KB，仅在需要时引入 |

## 目标架构

```
src/source/
├── index.html
├── package.json
├── vite.config.js
├── js/
│   ├── main.js                 # 应用入口
│   ├── core/                   # 状态、事件、API、i18n
│   ├── map/                    # Leaflet 地图工厂、图层、标记
│   ├── panels/                 # 信息面板、统计、图例、结果
│   ├── features/
│   │   ├── stargazing/         # 观星区域分析
│   │   ├── telescope/          # 望远镜模式
│   │   ├── mosaic/             # 马赛克拼接
│   │   └── weather/            # 天气云层
│   └── utils/                  # 工具函数
├── css/
│   ├── variables.css
│   ├── base.css
│   └── components/
└── test/                       # 前端测试
```

## 三阶段路线图

### Phase 1: 模块化 + 构建管线（3-5 天）

**目标**: 拆分文件，引入 Vite。**不改变任何业务逻辑。**

- 创建 `package.json`，npm 管理 Leaflet 等依赖
- 配置 Vite 开发服务器 + 生产构建
- 将 `app.js` 拆分为 ~15 个 ES modules
- 全局变量 → 模块导出 getter/setter
- CSS 引入 CSS Variables
- FastAPI 适配新的构建产物路径
- 删除 `styled_map_output/` 重复文件

**验收**: `npm run build` 后页面功能与重构前完全一致。每个模块文件 ≤300 行。

### Phase 2: 状态管理 + 可测试架构（3-4 天）

**目标**: 引入集中式状态，为核心模块写测试。

- 实现基于 Proxy 的响应式 Store
- 业务逻辑与 DOM 操作分离
- 事件总线解耦模块间通信
- 核心纯函数 ≥80% 测试覆盖
- CSS 按组件拆分

### Phase 3: 质量提升（2-3 天）

**目标**: 错误处理、性能优化、CI 集成。

- API 调用统一错误处理 + 用户友好提示
- Lighthouse 性能优化
- 无障碍增强（键盘导航、焦点管理）
- GitHub Actions 集成前端 test + lint

### Phase 4: 可选增强（按需）

- Alpine.js 引入评估
- TypeScript 迁移（模块 >30 或贡献者 >3 时）
- E2E 测试（Playwright）
- PWA 离线支持

## 风险控制

- **渐进式交付**: 每个 Phase 独立可交付，可随时暂停
- **向后兼容**: 每个 Phase 结束功能与重构前完全一致
- **Leaflet 插件兼容**: 如有 ES module 不兼容的插件，保留 CDN 加载方式
- **Aladin Lite 例外**: 通过 `window.A` 全局访问，不强行模块化

## 成功指标

| 指标 | 当前 | Phase 1 后 | Phase 2 后 |
|------|------|------------|------------|
| 最大 JS 文件行数 | 3,293 | <300 | <300 |
| JS bundle 大小 | ~90KB raw | ~30KB gzip | ~35KB gzip |
| 前端测试覆盖率 | 0% | 0% | ≥80% |
| HMR 开发体验 | 无 | 有 | 有 |
| 依赖版本锁定 | 否 | 是 | 是 |
