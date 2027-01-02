# DSH headless：免费通道与凭据配置

实测日期：2027-01-01 ～ 2027-01-02（本机出口 36.4.129.67 / CN）

## 现状（2027-01-02）

- DSH 已升级到 `0.4.0-rc.2`。
- `dsh-our-free-model@2.1.0` 与 0.4.0-rc.2 不兼容（peer 依赖只到 0.2.x），已被加载器跳过并报错；已从 `headless` profile 的依赖与 bundle 列表中移除。
- **headless 设计上不读 Web Models 保存的凭据**：`dsh-headless` bundle 明确禁用了 `credentials`、`authorization`、`deepseek-account`，只使用启动环境（含 `.env` 回退）里的 Key。因此截图里“已保存 DeepSeek (deepseek-official)”只对 Web/桌面 UI 生效，对 headless 不生效。
- 已把 DSH 凭据文件中保存的 `DEEPSEEK_API_KEY` 复制到 `C:\Users\DELL\.dsh\.env`（文件权限归属当前用户，不进仓库/知识库）。
- 直接运行 `dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"` 返回 `DSH_OK`，退出码 0（不额外注入环境变量）。
- **WorkBuddy 侧实调已确认（2027-01-02）**：WorkBuddy 在其本机终端执行 `dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"`，stdout 输出 `DSH_OK`，退出码 0；stderr 仅为模型列表与 reasoning 日志，无凭据内容。DSH 侧另经 `dsh.cmd --profile headless "..."` 验证同样通过（`dsh.ps1` 曾被当前 PowerShell 执行策略拦截）。

## WorkBuddy 调用方式

```powershell
# 最简，答案输出到 stdout
dsh --profile headless "任务描述"

# 机器可读事件流
dsh --profile headless --json "任务描述"

# 需要写文件时显式授权目录
dsh --profile headless --permission-mode workspace-write --add-dir "E:\my_knowledge_lib\my_obsidian_lib" "任务描述"
```

如果 WorkBuddy 的终端执行策略拦住了 `dsh.ps1`，可改用 `dsh.cmd`。

## 凭据来源与优先级（headless）

headless 不使用交互式凭据存储，Key 按启动环境解析：
1. 启动进程的环境变量 `DEEPSEEK_API_KEY`
2. 调用目录下的 `.env`
3. `C:\Users\DELL\.dsh\.env`（即 `$DSH_HOME/.env`）← 本次配置位置

如果以后更换/轮换了 DeepSeek Key：需要同时更新 `C:\Users\DELL\.dsh\.env`（或改用启动环境变量），否则 headless 仍会用旧 Key 失败。删除该文件即回到“仅启动环境”模式。

## 备选做法（环境变量）

```powershell
# 仅当前终端有效
$env:DEEPSEEK_API_KEY = "sk-..."

# 用户级持久化（需要重开 WorkBuddy / 终端）
setx DEEPSEEK_API_KEY "sk-..."
```

注意：用户级环境变量对本机同一 Windows 用户的所有进程可见；共享电脑慎用。不要把 Key 写进命令行历史、文档、截图或仓库。

## 免费通道（当前不可用）

- 2027-01-01 实测：`our-free-model` / `deepseek-v4.1-flash-free` → OpenCode `RATE_LIMIT`；`kilo-auto/free` → 连接超时。
- 2027-01-02：插件版本不兼容，已从 headless 移除。若要恢复免费路线，需要等 `dsh-our-free-model` 发布兼容 0.4.0 的版本再安装；不建议为 2.1.0 开版本豁免（插件管理器已提示可能崩溃/丢数据）。
- 免费上游可能记录 prompt；敏感内容请走自带 Key 的官方通道。

## 验证

```powershell
dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"
```

期望输出 `DSH_OK`（DSH 侧与 WorkBuddy 侧均已通过）。

## 安全边界

- `mygithub` 是 **public** 仓库（2027-01-01 通过 GitHub API 核实），任何 push 都公开可见，严禁提交 Key / PAT / 连接器令牌。
- Key 只放在 `C:\Users\DELL\.dsh\.env`、DSH 凭据文件或启动环境变量；都不在仓库 / 知识库 / Git 中。
- 仓库的 `.gitignore` 已排除 `.env`、`*.key`、`*.pem`、`*.secret`、`*.token` 等；`C:\Users\DELL\.dsh` 目录整体不在工作区，不会被 `git add`。
- 同机同一 Windows 用户下的进程（包括 WorkBuddy）理论上可读取 `.dsh\.env`，这是使用共享个人账户的固有边界；若需要更强隔离，可改用单独的系统服务账户运行 DSH。
