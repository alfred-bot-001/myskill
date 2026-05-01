# Commit message 生成规则

提交模式末尾自动生成 message 时按下面的规则来。生成后**永远要让用户确认/修改**，不要静默 commit。

## 格式

```
<type>(<scope>): <subject>

<body 列变更要点 — 每行一个点>

Refs: [L-NNN] [L-NNN] ...
Closes: [L-NNN] [L-NNN] ...
```

## type 选择（按 git diff 推断）

| 改动特征 | type |
|---|---|
| 新功能、新页面、新接口 | `feat` |
| 修 bug、修崩溃 | `fix` |
| 只改 .md / 注释 | `docs` |
| 不改行为的代码整理 | `refactor` |
| 加 / 改测试 | `test` |
| 改样式（wxss / css） | `style` |
| 依赖 / 配置 / CI | `chore` |
| 性能优化 | `perf` |

不确定时优先用 `feat`，不要用 `chore` 兜底。

## scope 选择

按今天动得最多的目录决定。例：

- 大部分 diff 在 `pages/inbox/` → `scope=inbox`
- 大部分在 `src/xiaoyu_server/api/mail.py` → `scope=mail-api` 或 `api`
- 跨多个 → 选最有代表性的，或省略括号

scope 取值要短（1-2 个词），一律小写，多词用连字符。

## subject 写法

- 不超过 60 字
- 中文/英文都行，跟项目其它 commit 保持一致
- 用动词起头：「接入」「修」「补」「重写」「拆」「合并」
- 不要句号
- 不要写废话「update」「fix bug」「improve code」

例：

| 差 | 好 |
|---|---|
| `update inbox.js` | `接入 mail/list 真后端 + 修 401 重试` |
| `fix bug` | `修 utils/api.js 401 死循环` |
| `add tests` | `补 reply 页 5 个 mock 用例` |

## body 写法

- 每个 bullet 是一行，开头 `- `
- 每行 ≤ 80 字，超过的拆开
- 只列**实质变更**，不列「修改了 xx 文件」这种 git diff 已经能看到的

例：

```
- pages/inbox/inbox.js 切换到 api.getMailList，去掉 globalData.mails mock
- utils/api.js 第 73 行的 401 重试改用 _retried 标记防递归
- test/run.js 配套加 3 个 401 用例
- PROJECT_TODO.md 标记 [F-003] [F-005] 完成 + 新增 [F-008] 等服务端 /health
```

## Refs vs Closes

- `Closes: [L-NNN]` — 这次提交把这件 todo 真的做完了（PROJECT_TODO.md 也标 ☑ 了）
- `Refs: [L-NNN]` — 跟这件 todo 相关但没做完（PROJECT_TODO.md 还是 ⏳ 或 □）

可以一行多个，空格分隔。

## 完整示例

```
feat(mail): 接入真后端 mail/list + 修 401 重试

- pages/inbox/inbox.js 改为调 api.getMailList，去掉 globalData.mails 兜底
- utils/api.js 修 401 重试死循环（_retried 标记）
- test/run.js 加 3 个 401 自动重试用例

Closes: [F-003] [F-005]
Refs: [B-007]
```

## 用户拒绝默认 message 时

如果用户回 "不行" / "重写" / "改成 xxx"，直接采纳用户的；不要争辩、不要解释规则。

如果用户给的 message 完全自由发挥（比如 "就写 wip"），照做但提醒一句 "Refs/Closes 我先不带了，你确定？"。
