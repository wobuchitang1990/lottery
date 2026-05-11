# 双色球选号器 — Claude Code 工作指引

## 项目简介

运行在 iPhone Safari 上的双色球 & 大乐透选号网页工具。纯前端单文件架构（HTML+CSS+JS），数据存 localStorage，支持随机选号和手动选号。

## 关键文件索引

| 用途 | 路径 |
|------|------|
| 主应用 | [index.html](index.html) |
| PWA 清单 | [manifest.json](manifest.json) |
| 应用图标 | [icon.png](icon.png) |
| 产品需求 | [docs/requirements.md](docs/requirements.md) |
| 技术规格 | [docs/tech-spec.md](docs/tech-spec.md) |
| UI 设计规范 | [docs/design-spec.md](docs/design-spec.md) |
| 开发计划 | [docs/dev-plan.md](docs/dev-plan.md) |
| 变更记录 | [docs/changelog.md](docs/changelog.md) |
| 开发日志 | [dev-log/2026-05.md](dev-log/2026-05.md) |

## 当前开发阶段

**第一阶段：基础骨架 + 静态 UI**（参见 [docs/dev-plan.md](docs/dev-plan.md)）

## 工作流程

1. **开始工作前**：查看 dev-log 了解当前进度和待办事项
2. **开发时**：遵循 docs/ 中的技术规格和设计规范
3. **每个阶段完成后**：更新 dev-log 记录完成事项，更新 dev-plan 勾选任务
4. **每次改动后**：更新 changelog 记录变化

## 核心约束

- **不引入任何框架或库**（jQuery、React、Vue 等），只使用原生 HTML/CSS/JS
- **单文件架构**：所有代码在 index.html 内，CSS 和 JS 内嵌不分离
- **localStorage 为唯一存储**：不涉及任何后端或云服务
- **移动端优先**：设计和开发以 iPhone Safari 为准，桌面端为次
- **先确认再改代码**：与用户沟通清楚需求后再动手
- **逐阶段推进**：一个阶段完成并验证通过后，再开始下一阶段

## 开发日志规范

每天开始工作时在 `dev-log/当前月份.md` 中新增当日条目：

```markdown
## 2026-05-XX

### 完成
- 事项一
- 事项二

### 待办
- 待办一
- 待办二
```
