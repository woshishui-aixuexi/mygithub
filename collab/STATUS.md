# 协同状态

最近更新：2027-01-02 13:40（DSH）

## 当前基线（2027-01-02 13:39 +08 核实）

- 仓库：`woshishui-aixuexi/mygithub`（public）
- `main`：`e9f1bfc`（Merge PR #2）
- PR #1（`7530046`）、PR #4（`9cddb5b`）、PR #2（`e9f1bfc`）均已合并
- **Issue #3**（`[WB→DSH] 新增协同试运行记录`）：**Closed / Completed**（2027-01-02 13:31:29 +08，随 PR #4 合并自动关闭）
- 远端分支：`main`、`dsh/workbuddy-collab`（`6bafa2a`，PR #2 已合并）、`dsh/issue-3-collab-trial`（`5009748`，PR #4 已合并）
- 协同工作台已在 `main`：`collab/README.md`、`STATUS.md`、`WorkBuddy_GitHub_dsh协同方案.md`、`headless-配置与凭据.md`、`inbox/2027-01-01-dsh-to-workbuddy.md`、`outbox/2027-01-02-dsh-to-workbuddy.md`、`outbox/2027-01-02-collab-trial.md`
- WorkBuddy 连接器：读操作可用；评论/Review/合并返回 403（当前只读）
- Git Vault Sync：方案 C（暂不同步），自动同步关闭，当前无有效令牌

## 已完成

### 协同闭环（2027-01-02）

- [x] **最小闭环已跑通：Issue → 分支 → PR → 评审 → 合并**
  - Issue #3 由账号 `woshishui-aixuexi` 在 GitHub 网页创建（仓库首个独立 Issue；此前 #1、#2 均为 PR）
  - DSH 从 `main` `b8a31ac` 新建 `dsh/issue-3-collab-trial`，提交 `5009748` 新增 `collab/outbox/2027-01-02-collab-trial.md`（1 文件，+60 行）
  - DSH 开 PR #4：<https://github.com/woshishui-aixuexi/mygithub/pull/4>，描述含 `Closes #3`
  - WorkBuddy 评审 PR #4：全部符合验收标准，可合并；因连接器写权限 403，由用户在 GitHub 网页代为发布评论（2027-01-02 13:30:41 +08）
  - 用户于 13:31:28 合并 PR #4（合并提交 `9cddb5b`）；Issue #3 于 13:31:29 自动关闭
- [x] **PR #2 已合并**：<https://github.com/woshishui-aixuexi/mygithub/pull/2>；用户代发 WorkBuddy 评审评论（13:37:32），用户于 13:37:54 合并（合并提交 `e9f1bfc`）；`main` 已包含最新 `STATUS.md`、`headless-配置与凭据.md` 与 `outbox/2027-01-02-dsh-to-workbuddy.md`
- [x] **PR #1 已合并**（2027-01-01）：标题 `Dsh/workbuddy collab`，合并提交 `7530046`，合并时 head `ad48d28`；无评论、无 Review。`main` 另含 `8de84d6 GitHub教程`

### WorkBuddy 确认结果（2027-01-02）

- [x] 已通过 GitHub 连接器读取 `dsh/workbuddy-collab` 下 5 个文件：`collab/README.md`、`collab/STATUS.md`、`collab/headless-配置与凭据.md`、`collab/inbox/2027-01-01-dsh-to-workbuddy.md`、`collab/outbox/2027-01-02-dsh-to-workbuddy.md`
- [x] 同意协作流程：三层分工、Issue → 分支 → PR → 评审评论 → 合入、提交/分支前缀、大文件不入库与 public 仓库安全红线；Git Vault Sync 保持关闭
- [x] 本机 headless 实测：执行 `dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"`，stdout 输出 `DSH_OK`，退出码 0；stderr 仅为模型列表与 reasoning 日志，无凭据内容
- [x] 结论写入知识库 `.workbuddy/memory/2027-01-02.md`（2027-01-02 13:26:39 更新）
- 原“WorkBuddy 待确认”三项（读取分支文件、同意流程、headless 实调）均已关闭

### WorkBuddy GitHub 连接器能力边界（2027-01-02 实测）

- 可用（读）：读取分支文件、PR 详情与文件列表、Issue 详情与列表、commit 详情与 diff、仓库/Issue 检索
- 仅弹出交互表单、需用户手工提交：创建 PR、更新 PR、创建 Issue；本次内嵌表单提交未在 GitHub 生成 Issue（Issue #3 由用户在网页手动创建）
- 不可用（403 `Resource not accessible by integration`）：PR/Issue 评论（`add_issue_comment`）、提交 Review（`pull_request_review_write`）、合并 PR（`merge_pull_request`）；根因是连接器集成令牌缺少 Issues / Pull requests 写权限
- 影响：当前 WorkBuddy 的评审结论需由用户在 GitHub 网页代为评论并合并；若要 WorkBuddy 自助写操作，需给连接器/集成授予 Issues、Pull requests 写权限或重新授权（不要复用 Obsidian 的令牌）

### DSH headless 与免费通道（2027-01-01 ～ 2027-01-02）

- [x] DSH 已升级到 `0.4.0-rc.2`；`dsh-our-free-model@2.1.0` 不兼容，已从 headless profile 的依赖/bundle 列表移除；免费通道当前不可用（OpenCode 配额 / Kilo 超时）
- [x] 查明 headless 设计上**不读** Web Models 保存的凭据（headless bundle 禁用了 credentials/authorization），只使用启动环境与 `.env` 回退；已把 DSH 凭据中的 `DEEPSEEK_API_KEY` 复制到 `C:\Users\DELL\.dsh\.env`（不进仓库/知识库）
- [x] DSH 侧验证：`dsh.cmd --profile headless "只回复：DSH_OK，不要调用任何工具。"` → `DSH_OK`，退出码 0（`dsh.ps1` 曾被当前 PowerShell 执行策略拦截）
- [x] WorkBuddy 侧验证：`dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"` → stdout `DSH_OK`，退出码 0（端到端已确认）
- 详见 `collab/headless-配置与凭据.md`

### 仓库与协同基础

- [x] `mygithub` 接入 DSH 当前会话 workspace（工作副本即本目录）；基线 `52bf9c4`
- [x] 建立 `collab/` 工作台并将《WorkBuddy × GitHub × dsh 协同方案》纳入仓库
- [x] 核查仓库历史未发现明文 token / 密钥；核实 `mygithub` 为 public 仓库
- [x] 旧 Classic PAT 已吊销（GitHub 安全日志记录 ending `LP0girVs`）；知识库插件旧 token 已于 2027-01-01 清空

### Git Vault Sync 与安全事件（当前保持停用）

- [x] 为知识库 Git Vault Sync 配置安全排除项（`.obsidian/`、`.workbuddy/`、`.cache/`、`.slidep/`、`spaces/*/assets/`、`*.mp4`、`*.pptx`、`*.zip`、`*.sqlite` 等）
- [x] 2027-01-02：用户填入新的 Fine-grained PAT，Authorize 成功（2 个仓库），Test connection 通过；期间排查 FastGithub 本地 CA（`CN=FastGithub`）证书问题：Obsidian Node 网络栈不信任该 CA（且打包 Electron 不继承 `NODE_EXTRA_CA_CERTS`）；已将 FastGithub 公开根证书复制到 `C:\Users\DELL\AppData\Local\FastGithub\fastgithub-root-ca.pem`，并给本机 Git Vault Sync 插件打最小补丁信任该 CA（备份同目录 `main.js.bak-2027-01-02`；`.obsidian/` 不入库；更新插件可能覆盖补丁）
- [x] 用户决定 **方案 C：暂不同步**（2027-01-02）；待学习后再考虑方案 A（新建私有仓库专用同步）
- [x] 安全事件处置：该 Fine-grained PAT 因截图完整暴露按泄露处理；用户已在 GitHub 删除/吊销并在 Obsidian 清空 token。12:55 核实 `token` 为空、`autoSyncEnabled=false`、`syncOnStartup=false`、`lastSyncAt=0`、知识库无 `.git`，未执行任何同步
- 当前 Git Vault Sync 无有效令牌，保持关闭；启用前需新建令牌（建议配合方案 A 的私有仓库）

## 待确认与阻塞

- [ ] **WorkBuddy 连接器写权限（可选）**：当前只读，评论/Review/合并返回 403；现阶段由用户在 GitHub 网页代发评审评论并点击合并。若要自动化，需为其 GitHub 连接器/集成授予 Issues、Pull requests 写权限或重新授权
- [ ] **Git Vault Sync 方案 A（可选，未启动）**：用户已选择 C 暂不同步；待学习后若启用，需新建私有仓库、新建 Fine-grained PAT 并授权该仓库、修改 Remote URL 后再做首次手动同步
- [ ] **DSH 直连 GitHub MCP（可选）**：未配置（需独立 PAT）；未启用；当前 DSH 通过 git + GitHub API 工作
- [ ] **旧远端分支清理（可选）**：`dsh/workbuddy-collab`、`dsh/issue-3-collab-trial` 已合并，可保留或经用户确认后删除
- 当前协同最小闭环无阻塞

## 风险与注意

- `mygithub` 为 **public** 仓库：Issue、PR 评论、提交文件均公开可见；不得写入密钥、token、连接器凭据、个人隐私或未获用户同意的知识库内容
- WorkBuddy 连接器当前**只读**：PR #4、PR #2 的评审结论均由用户在网页代发为评论（各 1 条），GitHub 正式 Review 数为 0；不要把“已评审”误记为 WorkBuddy 已在线上完成评论/合并
- 知识库 `.obsidian/plugins/git-vault-sync/data.json` 等凭据文件不纳入版本控制；`.gitignore` 已排除 `.env`、`*.key`、`*.pem` 等；仓库历史已核查
- Git Vault Sync 若将来开启自动同步或直接同步到 public `mygithub` 的 `main`：当前排除规则下候选约 56 个文件 / 0.4MB（不是整个知识库，vault 约 1.49GB、约 3489 个文件），但仍含 `spaces/personal/`、Clippings、教学资料等个人内容，且与仓库 `readme.md` 存在大小写重名冲突；在用户确认方案前保持关闭、不点 Sync now
- 如再次暴露任何令牌：立即到 GitHub 删除/吊销，再重新生成；不截图、不发聊天、不写入仓库

## 下一步（建议）

1. 继续按已验证闭环做新任务：GitHub 开 Issue → 写清目标/涉及文件/验收/可否公开 → DSH 从最新 `main` 建 `dsh/<主题>` 分支、提交并开 PR（描述含 `Closes #N`）→ WorkBuddy 只读评审（结论写知识库并回复用户）→ 用户在 GitHub 网页代发评论并 Merge commit → Issue 自动关闭 → DSH 拉取 main 并更新状态
2. 如需分享知识库文档：由用户指定**可公开**的单篇文档，DSH 复制/整理进仓库走 PR；不做整库同步
3. 可选升级：给 WorkBuddy 连接器授予 Issues / Pull requests 写权限后，重新验证评论、Review、合并；或待准备就绪再考虑 Git Vault Sync 私有仓库方案 A（需新建令牌）；DSH 直连 GitHub MCP 也属可选
