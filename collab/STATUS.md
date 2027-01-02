# 协同状态

最近更新：2027-01-02（DSH）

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
- [x] 2027-01-02：核实 DSH 已升级到 `0.4.0-rc.2`；`dsh-our-free-model@2.1.0` 不兼容，已从 headless profile 的依赖/bundle 列表移除
- [x] 2027-01-02：查明 headless 设计上**不读** Web Models 保存的凭据（headless bundle 禁用了 credentials/authorization）；已将 DSH 凭据文件中的 Key 复制到 `C:\Users\DELL\.dsh\.env`（不进仓库），直接运行 `dsh --profile headless` 返回 `DSH_OK`
- [x] 2027-01-02：为知识库 Git Vault Sync 配置安全排除项（`.obsidian/`、`.workbuddy/`、`.cache/`、`.slidep/`、`spaces/*/assets/`、`*.mp4`、`*.pptx`、`*.zip`、`*.sqlite` 等）；token 仍为空，自动同步仍关闭

## 待确认与阻塞

- [ ] **PR**：分支已就绪，尚未开 PR。链接：<https://github.com/woshishui-aixuexi/mygithub/pull/new/dsh/workbuddy-collab> ；可由 WorkBuddy 用 GitHub 连接器 `create_pull_request` 创建，或由用户在浏览器创建
- [ ] **DSH headless**：本机直接运行已通过（`DSH_OK`）；还需 WorkBuddy 侧实际调用一次 `dsh --profile headless "..."` 做端到端确认
- [ ] **Git Vault Sync 新 token**：`data.json` 中 `token` 为空；需用户在 GitHub 新建 Fine-grained PAT（仅 `mygithub`、Contents 读写、设有效期）后填入插件（旧 PAT 已吊销）
- [ ] **DSH 直连 GitHub MCP**：未配置（需独立 PAT）；未启用
- [ ] **WorkBuddy 侧**：请用 GitHub 连接器读取本分支 / PR，确认协同流程

## 风险

- 知识库 `.obsidian/plugins/git-vault-sync/data.json` 中原有明文 GitHub PAT（`ghp_…`），**已于 2026-12-31 吊销**，旧值已于 2027-01-01 清空。Git Vault Sync 若需继续使用，请另建 Fine-grained PAT（仅 `mygithub`、Contents 读写、设有效期）后填入。
- 已核实：该插件源码自身把 `${configDir}/plugins/${id}/data.json` 列入 `alwaysExclude`，同步时会跳过该文件；`mygithub` 仓库 `.gitignore` 已包含 `.obsidian/`；本地克隆历史未发现 `.obsidian` 或 `ghp_` 明文。当前 vault 的 `autoSyncEnabled=false`。
- 该 Obsidian 插件若在知识库开启自动同步，可能把整个 vault（约 867MB）推到 `mygithub` 的 `main`，与现有仓库内容冲突。建议继续禁用，或改为专用分支 / 仓库并显式排除 `.obsidian/`、`.workbuddy/`、`.cache/`、`spaces/` 资产等。
- 本仓库的 `.gitignore` 已加入凭据与大文件规则作为兜底，但不能替代轮换凭据。明文 token 仍可能被其他同步/备份工具带走，务必轮换并使用最小权限、带有效期的替代 token。

## 下一步（建议）

1. 用户在 GitHub 新建 Fine-grained PAT（仅 `mygithub`、Contents 读写、设有效期），填入 Obsidian 的 Git Vault Sync 并 Test connection；仍建议保持自动同步关闭，先手动同步确认。
2. WorkBuddy 侧调用 `dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"` 验证端到端通道。
3. 开并合入 PR：<https://github.com/woshishui-aixuexi/mygithub/pull/new/dsh/workbuddy-collab>。
4. 用一个小任务跑通 Issue → PR → 合并闭环（例：把一份知识库文档同步到 `04_Resources`）。
