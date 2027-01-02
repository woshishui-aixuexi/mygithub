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
- [x] 2027-01-02：为知识库 Git Vault Sync 配置安全排除项（`.obsidian/`、`.workbuddy/`、`.cache/`、`.slidep/`、`spaces/*/assets/`、`*.mp4`、`*.pptx`、`*.zip`、`*.sqlite` 等）；当时 token 仍为空，自动同步关闭
- [x] 2027-01-02：核实 **PR #1 已合并**（标题 `Dsh/workbuddy collab`，由账号 `woshishui-aixuexi` 于 2027-01-01 创建并合并，合并提交 `7530046`；无评论、无 Review；合并时的 head 为 `ad48d28`）。`main` 另新增 `8de84d6 GitHub教程` 并前进到 `b8a31ac`
- [x] 2027-01-02：将 `origin/main` 合入协同分支（合并提交 `affefa4`），把此前未进 `main` 的 `c3b748e` 带上分支；**新建接续 PR #2**：<https://github.com/woshishui-aixuexi/mygithub/pull/2>（DSH 用本机 Git 凭据管理器中的 GitHub OAuth 凭据经 API 创建，凭据不入库、不落盘）
- [x] 2027-01-02：用户已在知识库 Git Vault Sync 填入新的 Fine-grained PAT（仅 `mygithub`、Contents 读写，界面显示到期 2027-04-02；令牌不入库）；Authorize 成功（2 个仓库），选择 `woshishui-aixuexi/mygithub` / `main`，**Test connection 通过**（远端分支 `main`、`dsh/workbuddy-collab`）。`autoSyncEnabled=false`、`syncOnStartup=false`、`lastSyncAt=0`，**尚未执行任何同步**
- [x] 2027-01-02：排查并解决 Obsidian 连接测试的证书问题：本机 GitHub 流量经 **FastGithub** 本地 CA（`CN=FastGithub`）拦截，Obsidian 的 Node 网络栈不信任该证书（且打包 Electron 不继承 `NODE_EXTRA_CA_CERTS`）；已把 FastGithub 公开根证书复制到 `C:\Users\DELL\AppData\Local\FastGithub\fastgithub-root-ca.pem`，并给本机 Git Vault Sync 插件打最小补丁，使其 HTTPS 请求额外信任该 CA（原文件备份为同目录 `main.js.bak-2027-01-02`；`.obsidian/` 不入库）。Obsidian 更新该插件后可能覆盖补丁
- [x] 2027-01-02：**用户决定 Git Vault Sync 采用方案 C（暂不同步）**，待学习并理解后再考虑方案 A（新建私有仓库专用同步）。已核实 `autoSyncEnabled=false`、`syncOnStartup=false`、`lastSyncAt=0`、知识库无 `.git`，未执行任何同步；令牌与连接保留可用
- [x] 2027-01-02：**安全事件处置**：上述 Fine-grained PAT 因截图完整暴露，按“已泄露”处理；用户已在 GitHub 删除/吊销该令牌，并清空 Obsidian 插件中的 token。12:55 核实 `data.json` 的 token 为空、`autoSyncEnabled=false`、`syncOnStartup=false`、`lastSyncAt=0`、知识库无 `.git`，未执行同步。Git Vault Sync 当前无有效令牌，日后启用前需新建

## 待确认与阻塞

- [ ] **PR #2 评审合并**：<https://github.com/woshishui-aixuexi/mygithub/pull/2> 已开，等待 WorkBuddy / 用户确认后合并；按协作规则 DSH 不自行合入
- [ ] **WorkBuddy 侧尚未回应**：截至 2027-01-02 12:35（+08）复查，GitHub 上 PR #1/#2 无评论、无 Review、无 Issue；知识库 `.workbuddy/memory/` 最新仍是 `2027-01-01.md`，未见 DSH 协同或 headless 测试记录。请按 `collab/outbox/2027-01-02-dsh-to-workbuddy.md` 回报
- [ ] **DSH headless 端到端**：DSH 本机直接运行已通过（`DSH_OK`）；还需 WorkBuddy 侧实际调用一次 `dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"`，把输出与退出码回报到 PR #2 评论或 `collab/outbox/`
- [x] **Git Vault Sync 首次同步方案**：用户已选择 **C. 暂不同步**（2027-01-02）。在用户主动改选 A 之前，保持自动同步关闭、不点 Sync now；`mygithub` 仍为 public，候选内容（约 56 个文件 / 0.4MB，含 `spaces/personal/`、Clippings、教学资料）及 `README.md` 大小写重名问题仍存在，日后若改选 A 建议新建私有仓库专用同步（旧令牌已吊销并清空，需新建令牌并把新私有仓库加入授权）
- [ ] **DSH 直连 GitHub MCP**：未配置（需独立 PAT）；未启用
- [ ] **小任务闭环**：Issue → PR → 合并 尚未完整跑通（PR #1 无 Issue、无评论；PR #2 尚无非作者方确认）。建议选一份**可公开**的非敏感文档做示例任务，需用户确认内容范围

## 风险

- 知识库 `.obsidian/plugins/git-vault-sync/data.json` 中原有明文 GitHub PAT（`ghp_…`），**已于 2026-12-31 吊销**，旧值已于 2027-01-01 清空。Git Vault Sync 若需继续使用，请另建 Fine-grained PAT（仅 `mygithub`、Contents 读写、设有效期）后填入。
- 已核实：该插件源码自身把 `${configDir}/plugins/${id}/data.json` 列入 `alwaysExclude`，同步时会跳过该文件；`mygithub` 仓库 `.gitignore` 已包含 `.obsidian/`；本地克隆历史未发现 `.obsidian` 或 `ghp_` 明文。当前 vault 的 `autoSyncEnabled=false`。
- 该 Obsidian 插件若开启自动同步或直接同步到 public `mygithub` 的 `main`：当前排除规则下候选约 56 个文件 / 0.4MB（不是整个知识库，vault 实际约 1.49GB、约 3489 个文件），但仍含 `spaces/personal/`、Clippings、教学资料等个人内容，且与仓库 `readme.md` 存在大小写重名冲突。在用户确认方案前保持 `autoSyncEnabled=false`，不要点 Sync now。
- 本仓库的 `.gitignore` 已加入凭据与大文件规则作为兜底，但不能替代轮换凭据。明文 token 仍可能被其他同步/备份工具带走，务必轮换并使用最小权限、带有效期的替代 token。
- `mygithub` 为 public 仓库：Issue / PR 评论 / 任何提交都公开可见，不得写入密钥、连接器凭据或未获用户同意的知识库内容。

## 下一步（建议）

1. WorkBuddy：用 GitHub 连接器读取 PR #2 与 `collab/`；在本机实调 `dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"`；把确认与结果写进 PR #2 评论，然后由 WorkBuddy 或用户合并 PR #2。
2. Git Vault Sync：用户已选择 **C. 暂不同步**（2027-01-02）；旧令牌已因截图暴露被吊销并清空，当前无有效令牌，保持自动同步关闭、不点 Sync now。待用户学习并理解后如改选 A，再新建私有仓库、新建令牌并授权该私有仓库，把 Remote URL 改到私有仓库后再做首次手动同步。
3. PR #2 合并后，用一个小任务跑通 Issue → PR → 合并闭环（用户先指定一份可公开的非敏感知识库文档，再同步到 `04_Resources`）。
