# 与全局 TODO.md 的同步规则

## 边界

全局 TODO.md（用户工作计划目录里的那份）通常用户**自己也在写**——零碎想法、跨项目提醒、采购清单等等。本 skill 必须严格只动一块标记区域，不碰其它。

## 标记区块

```markdown
<!-- project_todo:start -->
（这一段由 project_todo skill 维护，不要手动改）

## 项目状态速览

| 项目 | 路径 | 未完成 | 进行中 | 上次更新 |
|---|---|---|---|---|
| 小羽客户端 | xiaoyu-wechat-native-client | 12 | 2 | 2026-04-29 |
| 小羽服务端 | xiaoyu-python-server | 8 | 1 | 2026-04-29 |

<!-- project_todo:end -->
```

## 操作规则

### 第一次同步

如果全局 TODO.md 里**没有** `<!-- project_todo:start -->` marker：

1. 在文件**末尾**追加一个新区块（不在中间插入，避免破坏用户的视觉结构）
2. 加一个空行做隔离

### 后续同步

每次提交模式都：

1. `Read` 全局 TODO.md 全文
2. 用正则定位 marker 区块
3. 重新生成中间内容（保留 marker 行不动）
4. `Write` 整个文件回去

### 表格更新逻辑

- 当前提交的项目对应行：刷新「未完成 / 进行中 / 上次更新」
- 其它项目行：保持不动
- 如果当前项目第一次出现：追加一行
- 如果某行的「上次更新」距今超过 90 天：在项目名后加 `⚠️` 提示用户该项目可能凉了

## 路径来源

全局 TODO.md 的路径**不能猜**，按下面优先级找：

1. `<project-root>/.project_todo_config.json` 里的 `global_todo_path`
2. anthropic-skills:todo-list 这个 skill 的约定（如果能从其内部脚本里读出）
3. 都没有 → `AskUserQuestion`：
   - 问题："你的全局 TODO.md 在哪？"
   - 选项：`~/工作计划/TODO.md` / `~/Documents/TODO.md` / 我自己输入路径

拿到后**写进** `.project_todo_config.json`，下次就不问了。

## 失败处理

- 全局 TODO.md 不存在 → 直接 `Write` 一个新文件，只含 project_todo 区块
- 文件存在但没写权限 → 跳过同步，告诉用户"项目 TODO 已更新但全局 TODO.md 写不动，自己看一眼"
- marker 错乱（比如只有 start 没有 end） → 不要试图修复，告诉用户哪行有问题，让他手动收拾

## 设计意图

为什么不把所有 todo 都堆全局 TODO.md？

- 全局 TODO.md 是**入口**，要轻
- 项目 TODO 是**实操清单**，要重，跟着代码走
- 跨项目时，看全局速览决定今天进哪个项目；进了项目后看 PROJECT_TODO.md 决定具体做啥
