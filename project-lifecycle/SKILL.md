---
name: project-lifecycle
description: >
  全生命周期项目开发管理系统，融合 Harness Engineering 理念（AI-native 软件交付、
  DORA 指标、渐进式交付、混沌工程、供应链安全、平台工程）。支持三种操作模式：
  (A) 新建项目——初始化项目基础文档库；(B) 新建小需求——在项目内启动独立需求文档目录；
  (C) 需求完成——将小需求文档智能合并回基础文档库。
  覆盖完整 SDLC 阶段：PRD、技术设计、安全设计与威胁建模、CI Pipeline、
  CD Pipeline 与发布策略、测试策略、Feature Flag 与渐进式交付、可观测性与 SLO、
  生产就绪检查与 Runbook、发布后复盘与持续改进。
  当用户提到以下任何内容时必须触发：新项目、初始化项目、项目 setup、bootstrap、
  新需求、新 feature、加功能、小需求、需求完成、合并文档、代码已合并、上线了、
  全生命周期、项目规划、CI/CD 设计、pipeline 设计、发布策略、canary 发布、
  蓝绿部署、混沌工程、DORA 指标、SLO/SLI、安全扫描、供应链安全、SBOM、
  feature flag、渐进式交付、平台工程、IDP、release orchestration、部署策略、
  回滚策略、云成本优化、生产就绪检查、post-mortem、事后复盘、runbook、on-call、
  PRD、技术设计、tech design、architecture doc、测试策略。
  即使用户只提到某一个阶段也应触发，引导用户了解完整生命周期或直接跳到所需阶段。
  也适用于"帮我规划一个项目"、"从零开始搭建开发流程"、"设计 DevOps 流程"、
  "写 CI/CD 方案"、"做发布计划"、"写个 post-mortem"等场景。
---

# Project Lifecycle — 全生命周期项目开发系统

面向中小型工程团队的端到端项目开发框架，将 Harness Engineering 核心理念融入
每个阶段，生成可直接存入 Git 仓库的 Markdown 文档体系。

支持中英双语——根据用户输入语言自动匹配输出语言，技术术语保留英文。

---

## 设计哲学

三个来自 Harness Engineering 的核心理念贯穿全流程：

1. **AI 速度悖论**：AI 加速了代码编写，但 60-70% 工程精力仍在"代码之后"。
   CI/CD pipeline 设计、发布编排、生产验证是真正瓶颈，skill 重点覆盖这些环节。

2. **安全左移**：安全从需求阶段就开始——PRD 含威胁建模，技术设计含安全架构，
   CI 含 SAST/SCA 扫描，发布前含 SBOM 校验。

3. **DORA 驱动效能**：用部署频率、变更前置时间、变更失败率、故障恢复时间
   四个指标衡量流程健康度，每次复盘必须采集。

---

## 双层文档架构

```
project-root/
├── docs/                        # 基础文档库（项目级，长期维护）
│   ├── README.md                # 项目概览 & 文档索引
│   ├── prd.md                   # 项目整体 PRD
│   ├── architecture.md          # 整体架构设计
│   ├── security.md              # 安全设计
│   ├── ci-pipeline.md           # CI 方案
│   ├── cd-pipeline.md           # CD & 发布策略
│   ├── testing-strategy.md      # 测试策略
│   ├── feature-flags.md         # Feature Flag 规范
│   ├── observability.md         # 可观测性 & SLO
│   ├── runbook.md               # 生产运维手册
│   └── dora-baseline.md         # DORA 指标基线
│
├── docs/features/               # 小需求文档（每个需求一个目录）
│   └── {feature-slug}/
│       ├── prd.md
│       ├── tech-design.md
│       ├── security-review.md
│       ├── test-plan.md
│       ├── release-checklist.md
│       ├── review-checklist.md
│       └── retro.md
│
└── docs/archive/                # 已完成需求归档
```

---

## 三种操作模式

### 判断当前模式

收到用户请求后，先判断属于哪种模式：

| 用户说的话 | 模式 |
|-----------|------|
| 新项目 / 初始化 / setup / bootstrap / 从零开始 | **模式 A：新建项目** |
| 新需求 / 新 feature / 加功能 / 开发 XX 功能 | **模式 B：新建需求** |
| 需求完成 / 合并文档 / 已上线 / merge / done | **模式 C：合并文档** |
| 只提到某个阶段（如"写 PRD"、"设计 CI"） | 先确认是项目级还是需求级，再进入对应模式 |

如果无法判断，直接问用户："这是一个新项目的初始化，还是在已有项目下新增一个需求？"

---

### 模式 A：新建项目（初始化）

目标：创建项目基础文档库，建立项目的"宪法"。

**流程：**

1. 收集项目基本信息：
   - 项目名称（slug-friendly，用于目录命名）
   - 项目简介（一句话描述）
   - 技术栈（语言、框架、部署目标）
   - 团队规模
   - 预期上线时间

2. 按顺序生成以下文档（每份都是"骨架版"，预留后续需求填充空间）：
   - 读取 `templates/project/readme.md` → 生成 `docs/README.md`
   - 读取 `templates/project/prd.md` → 生成 `docs/prd.md`
   - 读取 `templates/project/architecture.md` → 生成 `docs/architecture.md`
   - 读取 `templates/project/security.md` → 生成 `docs/security.md`
   - 读取 `templates/project/ci-pipeline.md` → 生成 `docs/ci-pipeline.md`
   - 读取 `templates/project/cd-pipeline.md` → 生成 `docs/cd-pipeline.md`
   - 读取 `templates/project/testing-strategy.md` → 生成 `docs/testing-strategy.md`
   - 读取 `templates/project/feature-flags.md` → 生成 `docs/feature-flags.md`
   - 读取 `templates/project/observability.md` → 生成 `docs/observability.md`
   - 读取 `templates/project/runbook.md` → 生成 `docs/runbook.md`
   - 读取 `templates/project/dora-baseline.md` → 生成 `docs/dora-baseline.md`

3. 创建空目录结构：`docs/features/` 和 `docs/archive/`

4. 输出所有文件到 `/mnt/user-data/outputs/`，打包供用户下载

**关键原则：** 项目级文档是"骨架"不是"完成品"——初始版本只需要方向性内容，
细节随着小需求的不断合并而逐步丰富。

---

### 模式 B：新建小需求

目标：在 `docs/features/{feature-slug}/` 下建立独立的需求文档集。

**流程：**

1. 收集需求信息：
   - 需求名称（slug-friendly）
   - 问题描述：解决什么痛点？
   - 用户故事（3-7 条）
   - 涉及的系统 / 服务
   - 预估复杂度（S / M / L / XL）

2. 根据复杂度决定生成哪些文档：

   | 复杂度 | 必须生成 | 可选生成 |
   |--------|---------|---------|
   | S (小) | prd.md, review-checklist.md | — |
   | M (中) | prd.md, tech-design.md, test-plan.md, review-checklist.md | security-review.md |
   | L (大) | 全部 7 份文档 | — |
   | XL (超大) | 全部 7 份 + 建议拆分为多个需求 | — |

3. 按需读取 `templates/feature/` 下的对应模板，填充用户提供的信息

4. 文档头部元数据格式：
   ```
   # {Feature Name}
   - **项目:** {project-name}
   - **作者:** {author}
   - **日期:** {today}
   - **状态:** Draft | In Review | Approved | Done
   - **复杂度:** S / M / L / XL
   - **分支:** feature/{feature-slug}
   ```

5. 输出到 `/mnt/user-data/outputs/features/{feature-slug}/`

**Git 工作流建议：**
```
1. git checkout develop && git pull
2. git checkout -b feature/{feature-slug}
3. 将文档放入项目的 docs/features/{feature-slug}/
4. 开发 & 提交代码
5. git push → 开 PR → Review → Merge
6. 触发模式 C 合并文档
```

---

### 模式 C：需求完成 → 合并到基础文档库

目标：将小需求中的关键信息提取并合并到项目级基础文档中。

**流程：**

1. 确认要合并的需求目录（用户指定或列出已完成的需求供选择）

2. 读取该需求目录下的所有文档

3. 按照合并规则（详见 `references/merge-rules.md`），提取并合并：

   | 需求文档 | 合并目标 | 合并内容 |
   |---------|---------|---------|
   | prd.md | docs/prd.md | 新增功能条目到功能清单 |
   | tech-design.md | docs/architecture.md | 新 API、数据模型、架构变更 |
   | security-review.md | docs/security.md | 新安全措施、已识别风险 |
   | test-plan.md | docs/testing-strategy.md | 更新测试覆盖范围 |
   | release-checklist.md | docs/runbook.md | 提取运维注意事项 |
   | review-checklist.md | 不合并 | 一次性文档，归档即可 |
   | retro.md | docs/dora-baseline.md | DORA 数据、改进 action items |

4. 生成合并变更摘要，展示给用户确认：
   ```
   === 合并摘要：feature/user-auth ===
   📄 docs/prd.md — 新增 2 条功能描述
   📄 docs/architecture.md — 新增 3 个 API 端点、1 张数据表
   📄 docs/security.md — 新增 JWT 认证方案
   📄 docs/runbook.md — 新增"Token 过期排查"条目
   📄 docs/dora-baseline.md — 更新本次迭代 DORA 数据
   ```

5. 用户确认后，生成更新后的基础文档

6. （可选）将需求目录移到 `docs/archive/{feature-slug}/`

**合并原则：**
- 不是拼接，是**智能融合**——新内容要融入基础文档的已有结构中
- 保持基础文档的一致性和可读性
- 如果新内容与已有内容冲突，标注冲突让用户决定
- 合并后在文档变更处添加来源标注：`<!-- merged from feature/{slug} {date} -->`

---

## 十大阶段详解

以下阶段同时适用于项目级和需求级文档，区别在于粒度：
- 项目级 = 方向性、框架性
- 需求级 = 具体、可执行

### 阶段 1：PRD（需求文档）

捕获"做什么"和"为什么"，不规定"怎么做"。

**项目级** (`docs/prd.md`)：项目愿景、目标用户画像、核心功能清单、成功指标、
安全与合规需求、DORA 目标、成本预算。

**需求级** (`features/{slug}/prd.md`)：问题陈述、用户故事、验收标准、
scope 边界、依赖项、时间线。

模板位置：`templates/project/prd.md` / `templates/feature/prd.md`

### 阶段 2：技术设计

描述"怎么做"——架构决策、数据模型、API 契约、取舍权衡。

**项目级** (`docs/architecture.md`)：系统架构总览、服务拆分、技术选型、
部署拓扑（多区域/多环境）、依赖项 SLA 评估。

**需求级** (`features/{slug}/tech-design.md`)：影响的服务、数据模型变更、
API 变更、ADR（Architecture Decision Record）、回滚方案。

模板位置：`templates/project/architecture.md` / `templates/feature/tech-design.md`

### 阶段 3：安全设计 & 威胁建模

安全是内建能力，不是事后检查。

**项目级** (`docs/security.md`)：安全架构总览、认证授权方案、数据加密策略、
安全扫描集成点（SAST/DAST/SCA 放在 pipeline 的哪个位置）、SBOM 策略。

**需求级** (`features/{slug}/security-review.md`)：本需求的 STRIDE 威胁建模、
新增攻击面分析、安全测试计划。

威胁建模参考：读取 `references/threat-modeling.md`

模板位置：`templates/project/security.md` / `templates/feature/security-review.md`

### 阶段 4：CI Pipeline 设计

从代码提交到制品产出的自动化流水线。

**项目级** (`docs/ci-pipeline.md`)：Pipeline 架构图（Mermaid）、
构建→测试→扫描→镜像→推送 全流程、质量门禁定义（覆盖率阈值、扫描标准）、
缓存与并行策略。

**需求级**：通常不单独生成 CI 文档，除非需求引入了新的构建流程。
如有需要，在 tech-design.md 中说明 CI 变更。

模板位置：`templates/project/ci-pipeline.md`

### 阶段 5：CD Pipeline & 发布策略

从制品到生产的部署编排。

**项目级** (`docs/cd-pipeline.md`)：环境晋升路径（dev→staging→canary→prod）、
发布策略选择矩阵（Canary/蓝绿/滚动）、自动回滚触发条件、Release Orchestration
（多服务协同发布）、审批流程、Policy-as-Code。

**需求级**：在 release-checklist.md 中指定本需求的发布策略。

发布策略参考：读取 `references/deployment-strategies.md`

模板位置：`templates/project/cd-pipeline.md`

### 阶段 6：测试策略

从单元测试到混沌工程的分层测试体系。

**项目级** (`docs/testing-strategy.md`)：测试金字塔、各层级覆盖率目标、
混沌工程实验框架、性能测试基线、Flaky Test 治理方案。

**需求级** (`features/{slug}/test-plan.md`)：本需求的测试用例、
测试数据准备、性能回归验证点。

混沌工程参考：读取 `references/chaos-experiments.md`

模板位置：`templates/project/testing-strategy.md` / `templates/feature/test-plan.md`

### 阶段 7：Feature Flag & 渐进式交付

用 Feature Flag 控制功能发布节奏。

**项目级** (`docs/feature-flags.md`)：Flag 命名规范、生命周期管理、
灰度放量策略、Flag 债务清理机制、A/B 实验框架。

**需求级**：如果本需求使用 Feature Flag，在 tech-design.md 或
release-checklist.md 中说明 flag 名称、放量计划、清理时间。

模板位置：`templates/project/feature-flags.md`

### 阶段 8：可观测性 & SLO 设计

让生产环境可见、可控、可预测。

**项目级** (`docs/observability.md`)：SLI/SLO/Error Budget 定义、
监控三支柱（Metrics/Logs/Traces）接入方案、告警分级、On-Call 轮值、
Dashboard 设计要点。

**需求级**：在 tech-design.md 中说明本需求新增的监控指标和告警规则。

模板位置：`templates/project/observability.md`

### 阶段 9：生产就绪检查 & Runbook

确保上线前万事俱备，上线后有章可循。

**项目级** (`docs/runbook.md`)：Production Readiness Checklist（对标 Harness
IDP Scorecards）、故障排查 SOP、容量规划、扩缩容策略、灾备方案。

**需求级** (`features/{slug}/release-checklist.md`)：本需求的 go/no-go 检查项、
数据迁移步骤、回滚操作手册。

模板位置：`templates/project/runbook.md` / `templates/feature/release-checklist.md`

### 阶段 10：发布后复盘 & 持续改进

每次发布都是学习机会。

**需求级** (`features/{slug}/retro.md`)：时间线回顾、DORA 指标采集（本次 vs
基线）、做得好的 / 待改进的、Action Items。

**项目级** (`docs/dora-baseline.md`)：通过模式 C 合并，持续更新 DORA 基线数据。

DORA 参考：读取 `references/dora-metrics.md`

模板位置：`templates/feature/retro.md` / `templates/project/dora-baseline.md`

---

## 团队协作铁律

以下三条规则来自实际 feedback，优先级最高，任何模式执行时都必须遵守：

### 铁律 1：先设计稿，再代码

任何 UI 或交互变更，固定顺序：

1. 读 Figma 现有设计
2. 用 `use_figma` 改设计稿
3. 截图确认
4. 再动前后端代码

**不许跳过设计环节。** 即使"只是小改一下"，也要走设计稿确认流程。

### 铁律 2：改完自动 commit + push

本地项目改完一个有意义的改动单元就立刻：

```bash
git add <相关文件>
git commit -m "动词开头的中文提交信息"
git push
```

不等用户说"提交"。但以下情况例外：
- 改了一半别提交（半成品不上远端）
- 含敏感信息（token/key/密码）要停下问用户
- 受保护分支（main/master）走 PR，不直接 commit

commit message 要求：
- 中文、动词开头（"接入""修""补""重写""拆""合并"）
- 不写废话（"update""fix bug""improve code"）

### 铁律 3：每对话开新分支 + 不自动合 main

进项目第一步看分支：

```bash
git branch --show-current
# 如果在 main → 立刻 checkout -b feature/xxx
```

规则：
- 所有 commit/push 落在 feature 分支上
- 不自动 merge/rebase 回 main
- 不自动开 PR
- 不直接在 main commit
- 跨项目联动（前后端同一需求）两边用同名分支前缀（如 `feature/user-auth`）

---

## 输出规范

所有文档为 Markdown 格式，遵循以下规则：

1. 标题层级清晰：h1 文档名，h2 章节，h3 子章节
2. 文档顶部包含元数据块（见模式 B 第 4 步的格式）
3. 语言简洁可扫读
4. 结构化数据用表格
5. 检查项用 task list（`- [ ]`）
6. 架构图用 Mermaid
7. 合并来源用 HTML 注释标注

文件输出到 `/mnt/user-data/outputs/`，模式 A 输出完整 `docs/` 目录，
模式 B 输出 `features/{slug}/` 目录，模式 C 输出更新后的基础文档。

---

## 引用资源索引

以下资源文件按需加载，不要一次性全部读取：

| 文件 | 何时读取 |
|------|---------|
| `references/merge-rules.md` | 执行模式 C（合并文档）时 |
| `references/dora-metrics.md` | 生成 DORA 相关文档或复盘时 |
| `references/deployment-strategies.md` | 设计发布策略时 |
| `references/threat-modeling.md` | 做安全设计或威胁建模时 |
| `references/chaos-experiments.md` | 设计混沌工程实验时 |
