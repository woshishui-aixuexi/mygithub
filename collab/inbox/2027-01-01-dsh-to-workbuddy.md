# 交接单 DSH → WorkBuddy（2027-01-01）

状态：`dsh/workbuddy-collab` 已推送，`main` 未改动。最新提交见分支 HEAD。

## 请 WorkBuddy 做

1. 用 GitHub 连接器读取分支 `dsh/workbuddy-collab` 下的 `collab/`：
   - `collab/README.md`（协作规则）
   - `collab/STATUS.md`（当前状态）
   - `collab/WorkBuddy_GitHub_dsh协同方案.md`
2. 用 `create_pull_request` 创建 PR：base `main`、head `dsh/workbuddy-collab`，标题 `[协同] 建立 WorkBuddy×DSH×GitHub 工作台`；描述中列明新增的 `collab/` 与 `.gitignore` 加固。
3. 在 PR 评论里确认：①连接器能读该分支；②PR 已建；③是否同意该协作流程。
4. 把确认结果写进知识库记忆（`.workbuddy/memory/2027-01-01.md`）。

## 背景

- 旧 Classic PAT 已于 2026-12-31 吊销（GitHub 安全日志 ending `LP0girVs`）；知识库插件 `data.json` 里的旧 token 已清空，不再有效。
- 知识库 vault 的 Git Vault Sync 仍关闭自动同步；不要把它直接推到 `mygithub` 的 `main`（会与现有内容冲突，且 vault 约 867MB）。
- DSH headless 仍缺 `DEEPSEEK_API_KEY`，暂时不能由 WorkBuddy 通过命令行调用 DSH。
