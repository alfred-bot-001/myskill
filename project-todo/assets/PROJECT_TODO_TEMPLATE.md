<!--
  PROJECT_TODO.md — 由 project_todo skill 维护
  早上："项目 todo" 查看
  晚上："项目提交" 刷新 + commit + push

  编辑规则：
   - 标记：□ 待办  ⏳ 进行中  ☑ 已完成  ~~取消~~
   - 编号 [L-NNN]：L 是层次首字母，NNN 是 3 位序号，永不重用
   - 优先级标签：[!high] [!med] [!low]（可选，置于标题前）
   - 完成日期：☑ 后追加 (2026-04-29)
-->

# 📋 PROJECT_TODO — {{PROJECT_NAME}}

**架构层次**：{{LAYERS_INLINE}}
**初始化于**：{{INIT_DATE}}
**上次提交**：{{LAST_COMMIT_DATE}}

---

## {{LAYER_1_NAME}}（{{LAYER_1_PREFIX}}）

<!-- 例：
□ [!high] [F-001] 接入真后端 mail/list
   备注：等服务端 /api/mail/list 完成后开做

⏳ [F-002] 修 401 自动重试死循环
   2026-04-28：定位到 utils/api.js 第 73 行，下次写 fix
   2026-04-29：fix 已写，待跑回归

☑ [F-003] Figma 主色绿化收尾 (2026-04-12)
-->


## {{LAYER_2_NAME}}（{{LAYER_2_PREFIX}}）

<!-- 例：
□ [!med] [B-001] /health 端点
□ [B-002] pytest 9 个 drift 修一下
-->


## {{LAYER_3_NAME}}（{{LAYER_3_PREFIX}}）

<!-- 例：
□ [!high] [D-001] 域名备案 / 切香港节点决策
□ [D-002] 写 Dockerfile + compose
-->


## {{LAYER_4_NAME}}（{{LAYER_4_PREFIX}}）

<!-- 例：
□ [Doc-001] 把 DEPLOY_PLAN.md 里 §6 checklist 实战补完
-->


---

## 📊 统计（提交时自动刷新）

- 未完成：{{COUNT_OPEN}}
- 进行中：{{COUNT_IN_PROGRESS}}
- 已完成：{{COUNT_DONE}}
- 取消：{{COUNT_CANCELLED}}

## 📜 最近 5 次提交摘要

<!--
| 日期 | commit | 关闭的 todo | 新增的 todo |
|---|---|---|---|
| 2026-04-29 | a3f2c19 | [F-003] [F-005] | [F-008] |
-->
