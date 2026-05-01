---
name: project-todo
description: 按项目维度管理"按层次组织"的待办清单。当用户说"项目 todo / 项目待办 / 看 todo / 我做到哪了 / 项目进展 / show project todo / project status / where am I"时进入【展示模式】，读取当前项目根的 PROJECT_TODO.md 并按层次（前端/后端/部署/...，由项目自定义）渲染编号待办。当用户说"项目提交 / 提交项目 / 收工 / 下班 / 项目结束 / project commit / wrap up / EOD"时进入【提交模式】，扫描 git diff 确认完成项、追问新发现的待办、刷新 PROJECT_TODO.md、同步全局 TODO.md 提醒条、自动生成 commit message 并 commit + push。即使用户只说"todo"或"提交"且语境明显指向当前项目时也应触发。这是用户的日常项目记忆系统，不要省略触发，宁可多触发一次让用户确认，也不要让用户每天打开项目时忘了上次做到哪。
---

# project_todo — 按项目分层的日常待办系统

## 这个 skill 解决什么

用户每天打开项目时常常忘了「上次做到哪一步、还剩什么没干」。每天结束时也容易忘记把进展沉淀下来。这个 skill 让 todo 跟着项目走（项目根 `PROJECT_TODO.md`），按用户自定义的"架构层次"组织，给每条待办一个**永不重用**的编号，方便日常引用。同时在用户的工作计划目录维护一份全局 `TODO.md`，每个项目占一行摘要，作为跨项目入口。

设计原则：
- **跟着代码走**：todo 跟项目代码一起 commit，换机器、换协作者都不会丢
- **层次稳定**：每个项目的层次（如"前端/后端/部署/文档"）一次确定，长期不变，便于建立肌肉记忆
- **编号永不重用**：编号一旦分配就跟着这条 todo，完成或删除也不复用，方便老 commit message 里的引用永远指向同一件事
- **两端闭环**：早上打开 = 展示模式快速回到状态；晚上结束 = 提交模式刷新清单 + 落盘

## 两种模式

### 展示模式（早上打开项目）

触发：项目 todo / 看 todo / 我做到哪了 / 项目进展 / today's tasks / where was I / project status

行为：

1. **定位项目根**
   - 如果用户在 Cowork 模式，从挂载的 workspace folders 里找
   - 多个挂载目录时优先选用户在对话中刚提到的那个；都没明显线索就 `AskUserQuestion` 让用户选
   - 单项目则直接用

2. **读取 PROJECT_TODO.md**
   - 路径 `<project-root>/PROJECT_TODO.md`
   - **不存在** → 走"首次初始化流程"（见下文）
   - **存在** → 解析并渲染

3. **渲染输出**

   严格按这个结构出，不要随意改：

   ```
   📋 项目：<项目名>（来自 PROJECT_TODO.md 头部 / 不然用文件夹名）
   🌳 架构层次：<L1> | <L2> | <L3> | ...

   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   <L1> 层（共 N 件，已完成 M 件）
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     □ [F-003] 待办标题
            备注一行（如有）
     ⏳ [F-005] 进行中的待办（带 ⏳ 图标）
            进度备注
     ☑ [F-001] 已完成的近期项（最多展示 3 条，超过则折叠为"... 还有 N 件已完成"）

   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   <L2> 层 ...
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     ...

   📊 总计：未完成 X 件 · 进行中 Y 件 · 已完成 Z 件
   📅 上次提交：YYYY-MM-DD（来自文件 footer）
   ```

   编号格式 `[L-NNN]`：L 是层次首字母（前端→F、后端→B、部署→D、文档→Doc，跟初始化时定的对应表来），NNN 是该层 3 位序号。如果两个层名首字母冲突，用 2 字母（如 F1/F2）。

4. **不主动建议下一步该做什么** — 让用户自己挑。但如果用户接着问"那我先干哪个"，可以基于优先级标签 `[!high]` `[!med]` 或截止日期推荐。

### 提交模式（晚上结束开发）

触发：项目提交 / 提交项目 / 收工 / 下班 / 项目结束 / project commit / wrap up / EOD

行为按顺序走，**不要跳步**：

1. **定位项目根 + 读 PROJECT_TODO.md**（同展示模式）

2. **看今天 git 改了什么**

   ```bash
   git -C <project-root> status --porcelain
   git -C <project-root> diff --stat
   git -C <project-root> diff --cached --stat
   git -C <project-root> log --since=midnight --oneline
   ```

   把变动的文件清单 + 几个关键 commit 信息整理出来，发给用户看。

3. **对照 todo 清单逐项确认（关键步骤，不要省）**

   用 `AskUserQuestion` 一次问 1-2 件事，不要一次塞 4 个问题让用户头大：

   - "PROJECT_TODO 里有这几件标记进行中的：[F-005]、[B-007]，今天有进展吗？" → 选项：完成 / 部分进展 / 没动
   - "看 git diff 像是动了 `pages/inbox/inbox.js`，是不是在做 [F-003]？" → 是/否
   - "今天有没有做了但不在清单里的事？" → 让用户自由文本补充新的待办

4. **更新 PROJECT_TODO.md**

   - 完成的：标 ☑ + 加完成日期
   - 进展的：保持 ⏳ + 在备注里追加新进展（带日期）
   - 新增的：分配新编号（继承所属层最大序号 +1）
   - 取消的：用 ~~删除线~~ 加原因，保留编号占位（编号永不重用）

5. **同步全局 TODO.md**

   全局 `TODO.md` 路径取自 anthropic-skills:todo-list 约定（用户工作计划目录里的 TODO.md）。如果不知道路径，先 `AskUserQuestion` 让用户提供，并把路径写进 `<project-root>/.project_todo_config.json` 记住，下次直接用。

   在全局 TODO.md 里维护一个由本 skill 管理的区块（用 marker 包起来）：

   ```markdown
   <!-- project_todo:start -->
   ## 项目状态速览（由 project_todo skill 维护）

   | 项目 | 路径 | 未完成 | 进行中 | 上次更新 |
   |---|---|---|---|---|
   | 小羽客户端 | xiaoyu-wechat-native-client | 12 | 2 | 2026-04-29 |
   | 小羽服务端 | xiaoyu-python-server | 8 | 1 | 2026-04-29 |
   <!-- project_todo:end -->
   ```

   每次提交模式都重写这一块；其它区块（用户手写的 TODO）不动。

6. **生成 commit message**

   规则：
   - subject 不超过 60 字
   - 格式：`<type>(<scope>): <动作总结>`
     - type 从 git diff 推断：`feat` / `fix` / `docs` / `refactor` / `test` / `chore` / `style`
     - scope 用今天动得最多的目录名或最相关的模块
   - body 列出 todo 引用：`Refs: [F-005] [F-003]`（关闭的写 `Closes: [F-005]`）
   - 总是包含 PROJECT_TODO.md 的更新

   把生成的 message 给用户看一遍，让用户确认或修改：

   ```
   建议的 commit message：
   ─────────────────────
   feat(inbox): 接入真后端 mail/list + 修 401 重试

   Closes: [F-003] [F-005]
   Refs: [B-007]

   - pages/inbox/inbox.js 切换到 api.getMailList
   - utils/api.js 修 401 死循环
   - PROJECT_TODO.md 标记完成 + 新增 [F-008]

   ─────────────────────
   要这个吗？(回车采纳 / 直接说改成什么)
   ```

7. **执行 git 三连**

   ```bash
   git -C <project-root> add .
   git -C <project-root> commit -m "<subject>" -m "<body>"
   git -C <project-root> push
   ```

   失败要清楚告诉用户哪一步挂了：
   - `add` 通常不会失败
   - `commit` 失败常见：pre-commit hook 拦了 → 把 hook 输出原样给用户
   - `push` 失败常见：远端有新提交 → 提示用户 `git pull --rebase` 后再重试，**不要自动 rebase**（用户的工作）；或没配 remote → 提示设置

   全部成功后输出 push commit hash + 远端 URL（如果有）：

   ```
   ✅ 已提交并推送
   Commit: a3f2c19
   Branch: main → origin/main
   远端：https://github.com/xxx/xxx
   ```

## 首次初始化流程

PROJECT_TODO.md 不存在时执行（不要默默生成空文件，要跟用户对一遍）：

1. **问层次**

   `AskUserQuestion`：

   - 问题："这个项目要分几层管 todo？"
   - 选项：
     - "前端 / 后端 / 部署 / 文档"（4 档默认，最常见）
     - "就一档（不分层）"（适合纯单仓单技术栈）
     - "我自己定"（让用户自由文本输入，逗号分隔）

2. **试图从 docs 推断初始 todo**（可选但很有用）

   - 找 `CLAUDE.md` / `docs/PRD.md` / `docs/PLAN.md` / `docs/ARCHITECTURE.md` / `docs/TODO_seed.md`
   - 如果有，简要扫一眼，提炼 3-5 个明显的初始待办做种子
   - 用户确认后写进 PROJECT_TODO.md

3. **生成文件**

   按 `assets/PROJECT_TODO_TEMPLATE.md` 模板写入项目根。

4. **配 `.project_todo_config.json`**

   ```json
   {
     "layers": [
       {"name": "前端", "prefix": "F"},
       {"name": "后端", "prefix": "B"},
       {"name": "部署", "prefix": "D"},
       {"name": "文档", "prefix": "Doc"}
     ],
     "global_todo_path": "/Users/.../工作计划/TODO.md",
     "next_seq": {"F": 1, "B": 1, "D": 1, "Doc": 1}
   }
   ```

   建议加进 `.gitignore`，避免协作者环境差异（路径硬编码）。

5. **第一次告诉用户**：
   "已经在 `<project-root>/PROJECT_TODO.md` 建好。以后每天上班说『项目 todo』查看，下班说『项目提交』收工。"

## 关键约束

- **永不复用编号**：即使删除了 [F-003]，再加新待办也是 [F-009] 而不是回填 [F-003]
- **不动用户的全局 TODO.md 中其它内容**：只维护 `<!-- project_todo:start -->` ... `<!-- project_todo:end -->` 之间的区块
- **不自动 push 到非 main/master 分支**：如果当前分支是其它，先 `AskUserQuestion` 确认
- **commit 前永远让用户看一眼 message**：不要静默 commit，他们要的是节省力气而不是失去控制
- **多项目时**：在用户没明说项目时，要 `AskUserQuestion` 让用户选，不要猜

## 参考资料

- 详细的编号规则与冲突处理 → `references/numbering.md`
- commit message 生成的更多例子 → `references/commit_message.md`
- 与全局 TODO.md 的边界约定 → `references/global_todo_sync.md`
- PROJECT_TODO.md 模板（首次初始化用）→ `assets/PROJECT_TODO_TEMPLATE.md`
