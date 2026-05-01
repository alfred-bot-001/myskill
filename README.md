# myskill

Claude Code Skills 合集，三个项目管理相关的 skill。

## Skills

### 📋 project-todo

按项目维度管理分层待办清单。两种模式：
- **展示模式**（早上）："项目 todo" → 查看当前项目进展，快速回到状态
- **提交模式**（晚上）："项目提交 / 收工" → 扫 git diff、确认完成项、刷新 PROJECT_TODO.md、同步全局 TODO.md、自动生成 commit message 并 push

核心特性：
- 每个项目根目录维护 `PROJECT_TODO.md`，跟着代码走
- 按架构层次组织（前端/后端/部署/文档，可自定义）
- 编号永不重用，方便跨 commit/PR 稳定引用
- 与全局 `TODO.md` 双向同步（marker 区块隔离，不碰用户手写内容）

包含参考文档：
- `references/numbering.md` — 编号规则与冲突处理
- `references/commit_message.md` — commit message 生成规则与示例
- `references/global_todo_sync.md` — 与全局 TODO.md 的边界约定
- `assets/PROJECT_TODO_TEMPLATE.md` — 首次初始化模板

### 🔄 project-lifecycle

全生命周期项目开发管理系统，融合 Harness Engineering 理念。三种操作模式：
- **模式 A**：新建项目 → 初始化基础文档库（PRD/架构/安全/CI/CD/测试/Feature Flag/可观测性/Runbook/DORA）
- **模式 B**：新建小需求 → 在 `docs/features/{slug}/` 建立独立需求文档集
- **模式 C**：需求完成 → 智能合并需求文档回基础文档库

核心特性：
- AI 速度悖论：重点覆盖 CI/CD pipeline、发布编排、生产验证等瓶颈环节
- 安全左移：PRD 含威胁建模，CI 含 SAST/SCA 扫描
- DORA 驱动：每次复盘采集四指标（部署频率/变更前置时间/变更失败率/故障恢复时间）
- 需求按复杂度（S/M/L/XL）决定文档生成范围

### ✅ todo-list

简洁的全局待办展示 skill。读取工作计划目录中的 `TODO.md`，按章节分组展示未完成项，高优先级置顶。支持标记完成和添加任务。

---

## 使用场景

| 场景 | 用哪个 Skill |
|------|-------------|
| 每天打开项目看进展 | project-todo（展示模式） |
| 每天下班收工提交 | project-todo（提交模式） |
| 从零开始规划新项目 | project-lifecycle（模式 A） |
| 在项目里加新功能 | project-lifecycle（模式 B） |
| 功能做完合并文档 | project-lifecycle（模式 C） |
| 看全局待办清单 | todo-list |
