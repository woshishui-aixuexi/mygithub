---
id: 20261231-203000-0001
title: WorkBuddy_GitHub_dsh协同方案
type: doc
space: research
database: ai_lab
status: draft
scene: 工具协同, WorkBuddy 任务编排
tool: WorkBuddy + GitHub MCP + dsh
risk: 不导出 WorkBuddy 连接器凭据；PAT 与 API Key 只存环境变量，不入库不进仓库
date: 2026-12-31
tags: [AI实验, GitHub, dsh, 协同]
created: 2026-12-31
updated: 2026-12-31
---

# WorkBuddy × GitHub × dsh 协同方案

## 结论

推荐采用**三层分工**架构：WorkBuddy 担任编排层，GitHub 连接器承担仓库读写，dsh（DeepSeek Harness）作为可选的执行与推理节点。该方案当前即可使用 GitHub 侧能力；dsh 侧需补齐 `DEEPSEEK_API_KEY` 后方可调用，若还需 dsh 直接访问 GitHub，再补 `GITHUB_PERSONAL_ACCESS_TOKEN` 并追加一条 MCP 配置。

## 已核实的环境基线（2026-12-31）

| 项目 | 实测状态 |
| --- | --- |
| GitHub 连接器 | 已连接，认证账号 `woshishui-aixuexi`，对 `mygithub`、`project-v1` 具备 admin/push 权限 |
| 本地 dsh | `@deepseek-ai/dsh` 0.2.2-rc.1，命令位于 `D:\AppData\npm\dsh`，配置目录 `C:\Users\DELL\.dsh` |
| dsh profiles | `desktop`（Electron 独占管理，CLI 拒绝 dump）、`web`；`desktop/cordis.patch.yml` 未配置 MCP 服务器 |
| dsh 模型连通性 | `dsh --profile headless` 返回 `MISSING_CREDENTIAL: llm-deepseek: no API key for provider route "deepseek-official"` |
| 用户知识库 | `E:\my_knowledge_lib\my_obsidian_lib`，交付物一律落 E 盘 |

## 分工矩阵

| 层级 | 承担方 | 职责 | 凭据要求 |
| --- | --- | --- | --- |
| 编排层 | WorkBuddy | 拆解任务、调度 GitHub 与 dsh、汇总校验、控制写入审批 | 无额外凭据 |
| 仓库层 | WorkBuddy GitHub 连接器 | 读写文件、Issue、PR、提交、检索仓库 | 已授权，无需 PAT |
| 执行层 | dsh headless | DeepSeek 模型推理、本地文件/终端工具、长任务执行 | `DEEPSEEK_API_KEY` |
| 直连层（可选） | dsh MCP 客户端 | 让 dsh 会话内直接调用 GitHub 工具 | `GITHUB_PERSONAL_ACCESS_TOKEN` |

## 路径 A：WorkBuddy 编排 + GitHub 连接器 + dsh 执行（推荐）

1. GitHub 侧全部由已连接的 GitHub 连接器完成，不向 dsh 导出任何 WorkBuddy 凭据。
2. WorkBuddy 通过命令行调用 dsh 执行推理或本地处理：

```bash
# 最简一次性任务，答案输出到 stdout
dsh --profile headless "任务描述"

# 机器可读事件流，便于程序解析
dsh --profile headless --json "任务描述"

# 需要写文件时显式授权目录与权限预设
dsh --profile headless --permission-mode workspace-write --add-dir "E:/my_knowledge_lib/my_obsidian_lib" "任务描述"
```

3. 补齐模型凭据后执行连通性验证：

```bash
export DEEPSEEK_API_KEY="你的密钥"
dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"
```

> 说明：可用 dsh 的 Web Models 页面写入凭据，替代临时环境变量；写入后无需在每次会话中重复 export。

## 路径 B：dsh 直接接入 GitHub MCP（可选增强）

GitHub 官方托管 MCP 端点为 `https://api.githubcopilot.com/mcp/`，支持 Bearer PAT。在 `C:\Users\DELL\.dsh\profiles\desktop\cordis.patch.yml` 末尾追加以下条目（不改动已有条目）：

```yaml
- id: mcp-github
  name: '@deepseek-ai/dsh-mcp-client'
  config:
    serverName: github
    transport: streamable-http
    url: https://api.githubcopilot.com/mcp/
    headers:
      Authorization: !!js '`Bearer ${process.env.GITHUB_PERSONAL_ACCESS_TOKEN}`'
    failOnStartupError: false
```

配置依据：`@deepseek-ai/dsh-mcp-client` 文档规定 `serverName` 为工具命名空间，工具以 `mcp__github__<tool>` 形式注册；`failOnStartupError: false` 表示令牌缺失时 dsh 仍可启动，仅 GitHub 工具不可用。修改后需重启 dsh Desktop 或等待 HMR 重载生效。

PAT 建议最小权限：仅勾选所需仓库的 `Contents`、`Issues`、`Pull requests` 读写；不要入库、不要提交到 `mygithub` 或 `project-v1`。

## 安全与边界

- 不导出、不复用 WorkBuddy 已连接 GitHub 连接器的内部令牌；dsh 若需 GitHub 访问，使用用户单独创建的 PAT。
- `dsh-mcp-client` 的 stdio 传输会清洗名称中含 `TOKEN`/`KEY`/`SECRET` 的环境变量；`streamable-http` 的 `!!js` 表达式在 dsh 主进程读环境变量，可绕过该清洗，务必保证环境变量仅在受信任终端中设置。
- dsh 的 `desktop` profile 由 Electron 独占管理，CLI 的 `--dump-config` 会报 `profile "desktop" is managed exclusively by the Electron application`；直接编辑 `cordis.patch.yml` 是受支持的覆盖方式。
- dsh 运行产生的会话、缓存默认位于 `C:\Users\DELL\.dsh`（程序固有目录）；本方案不新增 C 盘交付文件，所有方案文档与脚本均落 E 盘。

## 验证清单

- [ ] `export DEEPSEEK_API_KEY=...` 后，`dsh --profile headless "只回复：DSH_OK"` 返回 `DSH_OK`
- [ ] WorkBuddy 通过 GitHub 连接器完成一次 `mygithub` 只读检查（如读取 README）
- [ ] 如启用路径 B：设置 `GITHUB_PERSONAL_ACCESS_TOKEN` 后，在 dsh 中调用 `mcp__github__get_me` 返回 `woshishui-aixuexi`
- [ ] 检查 `cordis.patch.yml` 与知识库文件均未包含任何明文密钥

## 当前阻塞

dsh 侧缺少 `DEEPSEEK_API_KEY`，headless 模式尚不可用；路径 B 另需 `GITHUB_PERSONAL_ACCESS_TOKEN`。GitHub 连接器侧已就绪，无需等待。
