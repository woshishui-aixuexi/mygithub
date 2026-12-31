# 协同状态

最近更新：2026-12-31（DSH）

## 已完成

- [x] `mygithub` 仓库接入 DSH 当前会话 workspace（工作副本即本目录），`main` 基线 `52bf9c4`
- [x] 建立协同分支 `dsh/workbuddy-collab`，新增 `collab/` 工作台
- [x] 将《WorkBuddy × GitHub × dsh 协同方案》纳入仓库，GitHub 成为三方共享事实来源
- [x] 核查仓库历史，未发现明文 token / 密钥
- [x] 已推送分支 `dsh/workbuddy-collab` 到 origin（SSH 认证通过，push 需在授权 full access 下执行）

## 待确认与阻塞

- [ ] **PR**：分支已就绪，尚未开 PR。链接：<https://github.com/woshishui-aixuexi/mygithub/pull/new/dsh/workbuddy-collab> ；可由 WorkBuddy 用 GitHub 连接器 `create_pull_request` 创建，或由用户在浏览器创建
- [ ] **DSH headless**：`dsh --profile headless` 缺少 `DEEPSEEK_API_KEY`，WorkBuddy 暂无法通过命令行调用 DSH；当前 DSH 通过 Web 会话（deepseek 账号）运行
- [ ] **DSH 直连 GitHub MCP**：未配置（需独立 PAT）；未启用
- [ ] **WorkBuddy 侧**：请用 GitHub 连接器读取本分支 / PR，确认协同流程

## 风险

- 知识库 `.obsidian/plugins/git-vault-sync/data.json` 中**存在明文 GitHub PAT（`ghp_…`）**，且该插件 `remoteUrl` 指向 `mygithub`。建议立即轮换 / 吊销该 PAT，并确保该文件不被任何同步工具推送。
- 该 Obsidian 插件若在知识库开启自动同步，可能把 867MB 知识库推到 `mygithub` 的 `main`，与现有仓库内容冲突。建议禁用，或改为专用分支 / 仓库。
- 本仓库的 `.gitignore` 已加入凭据与大文件规则作为兜底，但不能替代轮换凭据。

## 下一步（建议）

1. 用户轮换泄露的 PAT；给 DSH 和 WorkBuddy 连接器分别配置最小权限凭据。
2. DSH 在授权下推送 `dsh/workbuddy-collab` 并开 PR。
3. 补齐 `DEEPSEEK_API_KEY`（或 Web Models 写入凭据）后，WorkBuddy 用 `dsh --profile headless` 调用 DSH。
4. 用一个小任务跑通 Issue → PR → 合并闭环（例：把一份知识库文档同步到 `04_Resources`）。
