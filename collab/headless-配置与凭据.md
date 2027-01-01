# DSH headless：免费通道与凭据配置

实测日期：2027-01-01（本机出口 36.4.129.67 / CN）

## 现状

- `headless` profile 已安装 `dsh-our-free-model@2.1.0`（bundle 已生效），provider 为 `our-free-model`。
- 当日实测结果：

| 路线 | 结果 |
| --- | --- |
| `our-free-model` / `deepseek-v4.1-flash-free` | `RATE_LIMIT: Free usage limit reached`（OpenCode Zen） |
| `our-free-model` / `kilo-auto/free` | `TRANSPORT: Connect Timeout` |
| 默认 `deepseek-official`（模型 `deepseek-flash`） | `MISSING_CREDENTIAL`（headless 读不到 API Key） |
| `deepseek-account`（模型 `deepseek-flash`） | `ACCOUNT_SIGN_IN_REQUIRED` |

结论：headless 目前在匿名免费通道上跑不通；先把 API Key 提供给 DSH，或等免费额度恢复 / 网络可达后切回 `our-free-model`。`headless` 默认模型已恢复为默认（`deepseek-official` / `deepseek-flash`）。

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

## 让 headless 拿到 API Key（二选一）

**方式 A（推荐，WorkBuddy 拿不到 Key）**

1. 打开 DSH Web GUI → 设置 → Models（Web Models），填入 DeepSeek API Key 并保存。
2. 该 Key 进入 DSH 凭据服务（位于 `C:\Users\DELL\.dsh`，不在仓库 / 知识库 / Git）。
3. 重启或重新执行 headless 即可读到；WorkBuddy 只负责调用 `dsh`，不接触 Key。

**方式 B（环境变量）**

```powershell
# 仅当前终端有效
$env:DEEPSEEK_API_KEY = "sk-..."

# 用户级持久化（需要重开 WorkBuddy / 终端）
setx DEEPSEEK_API_KEY "sk-..."
```

注意：用户级环境变量对本机同一 Windows 用户的所有进程可见；共享电脑慎用。不要把 Key 写进命令行历史、文档、截图或仓库。

## 切回免费通道（可选）

把 `C:\Users\DELL\.dsh\profiles\headless\cordis.patch.yml` 写成：

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: our-free-model
    model: deepseek-v4.1-flash-free
```

免费上游（OpenCode Zen / Kilo）可能限流、区域受限或超时，且可能记录 prompt；不要发送敏感内容。`kilo-auto/free` 等 Kilo 模型 id 同样可用（视网络而定）。

## 验证

```powershell
dsh --profile headless "只回复：DSH_OK，不要调用任何工具。"
```

期望输出 `DSH_OK`。

## 安全边界

- `mygithub` 是 **public** 仓库（2027-01-01 通过 GitHub API 核实），任何 push 都公开可见，严禁提交 Key / PAT / 连接器令牌。
- Key 只放在 DSH 凭据服务或用户环境变量；仓库的 `.gitignore` 已排除 `.env`、`*.key`、`*.pem`、`*.secret`、`*.token` 等。
- 免费通道与 WorkBuddy 账号渠道会把请求发往第三方上游，敏感资料请走自带 Key 的官方通道。
