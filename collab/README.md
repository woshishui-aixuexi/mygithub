# WorkBuddy × DSH × GitHub 协同工作台

> 共享仓库：<https://github.com/woshishui-aixuexi/mygithub>（main 分支）
> 建立：2026-12-31 · 维护：WorkBuddy + DSH

## 三层分工

| 角色 | 负责 | 接入方式 |
| --- | --- | --- |
| WorkBuddy | 任务编排、内容生产、知识库（`E:\my_knowledge_lib\my_obsidian_lib`）维护、写入审批 | WorkBuddy GitHub 连接器（账号 `woshishui-aixuexi`） |
| DSH | 推理与执行、代码/文档处理、本地 Git 操作 | 本仓库 + 当前会话 workspace 的 Git 工作副本 |
| GitHub | 三方唯一共享事实来源、任务与评审记录 | `mygithub` 仓库的 Issue / PR / 文件 |

## 目录约定

- `collab/README.md`：本文件，协作规则入口
- `collab/STATUS.md`：当前状态、阻塞与下一步
- `collab/WorkBuddy_GitHub_dsh协同方案.md`：三层分工方案（源自在库文档）
- `collab/PLAYBOOK.md`：协同操作手册（私有 handoff 复核流程、GitHub 周日志、学习闭环、安全红线）
- `collab/journal/`：协同日志（脱敏，日记录/周发布；由 DSH 经 PR 提交）
- `collab/inbox/`：WorkBuddy → DSH 的交接单（可选；优先用 Issue）
- `collab/outbox/`：DSH → WorkBuddy 的交付说明（可选；优先用 PR / Issue 评论）
- 仓库原有的 `01_Work`、`02_Study`、`03_Snippets`、`04_Resources` 保持不变

## 协作流程

1. **建任务**：在 GitHub 开 Issue。标题前缀 `[WB→DSH]` 或 `[DSH→WB]`，标签 `from-workbuddy` / `from-dsh`。
2. **DSH 动手**：`git pull` → 新建 `dsh/<主题>` 分支 → 修改 → 提交 → 推送 → 开 PR（写清改了什么、如何验证）。
3. **WorkBuddy 动手**：通过 GitHub 连接器读 Issue / PR / 文件；回报写 Issue 评论，或落到 `collab/outbox/`。
4. **评审合入**：任何一方改动都经 PR 进入 `main`；未确认不合入。
5. **大文件不入库**：课件、视频等约 750MB 的 `spaces` 资产留在 E: 知识库，GitHub 只放文本与轻量文件。

## 提交与分支约定

- 提交前缀：`[DSH]` / `[WB]` / `[MIX]`
- 格式：`[DSH] 动词 对象（范围）`，例：`[DSH] 新建协同工作台文档 collab/`
- 分支：`dsh/<主题>`、`wb/<主题>`；合入统一走 PR

## 安全红线

- 本仓库为 **public**（2027-01-01 核实），任何 push 都会公开可见。
- 禁止提交任何 token、密钥、`.env`、`*.key`、`*.pem`，以及 `.obsidian/plugins/git-vault-sync/data.json`。
- PAT 只存环境变量；WorkBuddy 连接器凭据**不导出**给 DSH。
- DSH 如需直连 GitHub MCP，使用单独创建的最小权限 PAT（Contents / Issues / Pull requests），不复用 Obsidian 插件或 WorkBuddy 连接器的令牌。
- `http.sslverify=false` 只作用于本机，勿写入仓库配置。

## 入口

- 协同方案：`collab/WorkBuddy_GitHub_dsh协同方案.md`
- 当前状态：`collab/STATUS.md`
- headless 与凭据配置：`collab/headless-配置与凭据.md`
