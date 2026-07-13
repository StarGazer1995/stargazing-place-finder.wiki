# 多仓库管理方案

> **状态**: Draft · **日期**: 2026-07-13  
> 📋 相关任务在 [Notion 项目看板](https://app.notion.com/p/39ab3b0281c481e684d0dbc5ecd41805) → 筛选 `Module = MCP_server` + `Type = 📝 Docs`  
> 完整版参见: [`docs/multi_repo_management.md`](https://github.com/StarGazer1995/stargazing-place-finder/blob/main/docs/multi_repo_management.md)

## 三个仓库的依赖关系

```
stargazing-core (PyPI)        ← 共享数据模型、枚举、工具函数
        ↓ 依赖
stargazing-place-finder (PyPI) ← 光污染分析、GIS、Web 前端
        ↓ 依赖
mcp-stargazing (PyPI)         ← MCP 协议服务层，15 个工具
```

严格线性的依赖链意味着：**底层变更需要逐层向上传播**，每一步都是独立的 PR + PyPI 发布。

## 当前工作流痛点

### 多米诺骨牌效应

```
Core 新增字段 → Core PR + PyPI 发布 → 
SPF 适配 + PyPI 发布 → MCP 适配 + PyPI 发布
```

一个简单的变更可能需要 3 天才能在所有下游生效。

### 多仓库状态不可见

想知道三个仓库各自在哪个分支、有没有未提交更改，需要手动 `cd` 三次。

### 跨仓库分支不同步

同一次跨仓库特性，SPF 和 Core 需要手动保持同名分支。

### 无法一键测试

没有一个命令能同时在三个仓库运行 `uv run pytest`。

## 方案对比

| 方案 | 结论 |
|------|------|
| **合并为 Monorepo** | ❌ 迁移成本太高。Python monorepo 工具链不成熟（`uv workspaces` 仍在 beta），三个仓库 Python 版本要求不同（3.9/3.12/3.13），破坏现有 PyPI OIDC 发布流程 |
| **保持现状不加工具** | ⚠️ 短期可行，但随着功能增长摩擦会越来越大 |
| **多仓库 + 轻量编排工具** | ✅ **推荐**。不改变仓库结构，渐进式增强 |

## 推荐方案

### 工具组合

| 用途 | 工具 | 说明 |
|------|------|------|
| 状态一览 | **gita** | Python 编写，`pip install gita`，彩色表格显示所有仓库分支/状态 |
| 批量命令 | gita exec | `gita exec "uv sync && uv run pytest"` |
| IDE 工作区 | **VS Code Multi-root** | 已有 `mcp-stargazing.code-workspace`，需增强 tasks |
| 跨仓库分支 | **repo-sync.sh** | 自定义 10 行脚本 |

### 日常使用示例

```bash
# 状态一览
gita ll
# stargazing-core            main      [✓]  ← clean
# stargazing-place-finder    feat/xxx  [M]  ← 有未提交修改
# mcp-stargazing             main      [↑2]  ← 领先远程 2 提交

# 批量操作
gita fetch                    # 所有仓库 fetch
gita -g upstream exec "uv run pytest"  # 只在上游仓库跑测试
repo-sync branch feat/new-weather  # 三个仓库创建同名分支
```

## 跨仓库发布流程

### 加速策略：不等 PyPI 发布

底层仓库 PR merge 后，下游可以**不等 PyPI 发布**就开始准备 PR：

```bash
# 临时使用 git 依赖（仅开发阶段）
uv add "stargazing-core @ git+https://github.com/StarGazer1995/stargazing-core@main"
```

等 PyPI 发布完成后再切回版本号依赖。这可以将 3 天的链路压缩到 1 天内。

### 发布前一致性检查

```bash
./scripts/release-chain.sh
# 输出:
# stargazing-core:       PyPI=0.4.0  pyproject.toml=0.5.0  ← 待发布
# stargazing-place-finder → core: ">=0.4.0"                  ← 需要更新
# mcp-stargazing → SPF: ">=0.7.0"                            ← OK
```

## 一键配置

```bash
pip install gita
cd ~/workspace
gita init
gita add stargazing-core stargazing-place-finder mcp-stargazing
gita group add upstream stargazing-core
gita group add midstream stargazing-place-finder
gita group add downstream mcp-stargazing
```
