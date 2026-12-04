# myVPS

> 仅供个人自用。

这个仓库不放项目代码，只用来开一个 **GitHub Codespace**，把它当成一台轻量 Linux VPS 用：用 `gh` 通过 SSH 登录，在上面跑命令、装软件、临时起服务。

## 环境

环境由 [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json) 定义：

- 镜像：`mcr.microsoft.com/devcontainers/base:ubuntu`
- 功能：`sshd`，用来 SSH 登录
- 机器：`hostRequirements.cpus = 2`，即 Codespaces 最小的 2 核 / 8 GB 机型（没有 1 核的选项）

## 准备

1. 安装 [GitHub CLI](https://cli.github.com/) 并登录：`gh auth login`
2. 给 token 加上 codespace 权限（只需要做一次）：

   ```bash
   gh auth refresh -h github.com -s codespace
   ```

## 常用命令

```bash
# 创建（基于本仓库）
gh codespace create -R KeloShen/myVPS

# 列出 / 查看
gh codespace list
gh codespace view

# SSH 登录
gh codespace ssh

# 端口转发（本地 8080 -> codespace 8080）
gh codespace ports forward 8080:8080

# 用完手动停机，省额度
gh codespace stop

# 删除
gh codespace delete
```

想用普通 `ssh` 或 VS Code Remote-SSH 连接的话，先生成 ssh 配置：

```bash
gh codespace ssh --config >> ~/.ssh/config
```

## 和真正 VPS 的区别

| | 真 VPS | Codespace |
|---|---|---|
| 常驻运行 | ✅ | ❌ 闲置后自动停机（默认 30 分钟，最长 240 分钟） |
| 公网 IP | ✅ | ❌ 只能通过端口转发，或把端口设为 public |
| 数据持久 | ✅ | ⚠️ 停机后数据还在，但**停机满 30 天会被自动删除** |
| 费用 | 按月付费 | 每月有免费额度，超出部分按用量计费 |

所以它适合临时用的开发 / 实验环境，不适合跑 7×24 的服务。

## 费用说明

- 个人账号每月有免费的计算时长和存储额度，具体以 GitHub 账单页为准。核数越多，额度用得越快：2 核每小时消耗 2 核小时，4 核消耗 4 核小时。
- 停机后不再消耗计算时长，但存储会一直计费，直到 codespace 被删除。
- 在 **Settings → Billing and licensing** 里把 Codespaces 的消费上限设为 **$0**，额度用完后只会停用，不会产生扣费。

## 注意

- 重要的文件要及时提交 / 推送，或者备份到别的地方。codespace 被删除后，里面的数据都会丢。
- 不要在 codespace 里存放密钥、密码等敏感信息。
