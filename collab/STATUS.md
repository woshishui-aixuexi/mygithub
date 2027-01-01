# 协同状态

最近更新：2027-01-01（DSH）

## 已完成

- [x] `mygithub` 仓库接入 DSH 当前会话 workspace（工作副本即本目录），`main` 基线 `52bf9c4`
- [x] 建立协同分支 `dsh/workbuddy-collab`，新增 `collab/` 工作台
- [x] 将《WorkBuddy × GitHub × dsh 协同方案》纳入仓库，GitHub 成为三方共享事实来源
- [x] 核查仓库历史，未发现明文 token / 密钥
- [x] 已推送分支 `dsh/workbuddy-collab` 到 origin（SSH 认证通过，push 需在授权 full access 下执行）
- [x] 旧 Classic PAT 已吊销（GitHub 安全日志记录 ending `LP0girVs`）
- [x] 知识库 `.obsidian/plugins/git-vault-sync/data.json` 中的旧 token 值已清空（2027-01-01）
- [x] 新建 WorkBuddy 交接单：`collab/inbox/2027-01-01-dsh-to-workbuddy.md`
- [x] headless profile 安装 `dsh-our-free-model@2.1.0`（可供免费模型使用）；实测免费通道当前受限（OpenCode 配额 / Kilo 超时），已恢复默认模型
- [x] 新增《DSH headless：免费通道与凭据配置》：`collab/headless-配置与凭据.md`
- [x] 核实 `mygithub` 为 public 仓库，仓库内不得出现任何密钥

## 待确认与阻塞

- [ ] **PR**：分支已就绪，尚未开 PR。链接：<https://github.com/woshishui-aixuexi/mygithub/pull/new/dsh/workbuddy-collab> ；可由 WorkBuddy 用 GitHub 连接器 `create_pull_request` 创建，或由用户在浏览器创建
- [ ] **DSH headless**：已装 `dsh-our-free-model`，但免费通道当前 RATE_LIMIT/超时；需在 DSH Web Models 存 Key（或用户环境变量 `DEEPSEEK_API_KEY`）后 WorkBuddy 才能调用 `dsh --profile headless`；当前 DSH 会话通过 Web 运行（deepseek-official）
- [ ] **DSH 直连 GitHub MCP**：未配置（需独立 PAT）；未启用
- [ ] **WorkBuddy 侧**：请用 GitHub 连接器读取本分支 / PR，确认协同流程

## 风险

- 知识库 `.obsidian/plugins/git-vault-sync/data.json` 中原有明文 GitHub PAT（`ghp_…`），**已于 2026-12-31 吊销**，旧值已于 2027-01-01 清空。Git Vault Sync 若需继续使用，请另建 Fine-grained PAT（仅 `mygithub`、Contents 读写、设有效期）后填入。
- 已核实：该插件源码自身把 `${configDir}/plugins/${id}/data.json` 列入 `alwaysExclude`，同步时会跳过该文件；`mygithub` 仓库 `.gitignore` 已包含 `.obsidian/`；本地克隆历史未发现 `.obsidian` 或 `ghp_` 明文。当前 vault 的 `autoSyncEnabled=false`。
- 该 Obsidian 插件若在知识库开启自动同步，可能把整个 vault（约 867MB）推到 `mygithub` 的 `main`，与现有仓库内容冲突。建议继续禁用，或改为专用分支 / 仓库并显式排除 `.obsidian/`、`.workbuddy/`、`.cache/`、`spaces/` 资产等。
- 本仓库的 `.gitignore` 已加入凭据与大文件规则作为兜底，但不能替代轮换凭据。明文 token 仍可能被其他同步/备份工具带走，务必轮换并使用最小权限、带有效期的替代 token。

## 下一步（建议）

1. 用户轮换泄露的 PAT；给 DSH 和 WorkBuddy 连接器分别配置最小权限凭据。
2. DSH 在授权下推送 `dsh/workbuddy-collab` 并开 PR。
3. 补齐 `DEEPSEEK_API_KEY`（或 Web Models 写入凭据）后，WorkBuddy 用 `dsh --profile headless` 调用 DSH。
4. 用一个小任务跑通 Issue → PR → 合并闭环（例：把一份知识库文档同步到 `04_Resources`）。
