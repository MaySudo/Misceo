# 快速开始

[English](getting-started.md) · [返回 README](../README.zh-CN.md)

本文介绍如何安装已发布二进制文件、创建私有配置、连接 Claude Code，并验证流量
确实经过 Misceo。

## 1. 检查平台

需要 Node.js 18 或更高版本和 npm。安装后的平台可执行文件已经包含运行时和完整管理界面。

当前已发布 macOS arm64/x64、Linux glibc arm64/x64 和 Windows x64 平台包。
Linux musl 发行版暂未列入 npm 支持目标。

## 2. 安装

```bash
npm install --global @misceo/cli
```

不要使用 `--omit=optional`。Launcher 会从 optional dependencies 中选择对应平台
的二进制包。

确认命令可用：

```bash
misceo doctor
```

如果还没有配置，`doctor` 可能报告缺少设置，但这仍能证明 launcher 已经找到。

## 3. 创建私有工作目录

macOS、Linux 或 PowerShell：

```bash
mkdir my-misceo
cd my-misceo
misceo init --mode balanced
```

`misceo init` 会创建 `.env`，并在系统支持时设置私有文件权限。除非明确添加
`--force`，否则它拒绝覆盖已有文件。

可用预设：

```bash
misceo init --mode quality-first
misceo init --mode balanced
misceo init --mode savings-first
```

在新目录中只执行其中一个。需要把环境文件写到其他位置时使用 `--output PATH`。

## 4. 添加服务商凭据

打开 `.env`，为启用的后端添加凭据：

```dotenv
ANTHROPIC_API_KEY=your-anthropic-key
ZAI_API_KEY=your-zai-key
```

不要提交、分享或把该文件粘贴到 Issue 中。

## 5. 检查配置

```bash
misceo doctor
```

Doctor 会检查运行时、配置结构、必需凭据是否存在、端点格式、监听安全和价格覆盖。
它不会连接服务商、验证凭据或证明模型当前可用。

缺少价格的警告不会阻止启动，配置错误会阻止启动。

## 6. 启动

```bash
misceo start
```

该命令以前台方式运行，并输出两个本地地址：

- 代理：`http://127.0.0.1:4141`
- 管理界面：`http://127.0.0.1:5141`

保持终端打开。按 `Ctrl+C` 可以正常停止并刷新当前流量日志。

常用监听参数：

```bash
misceo start --port 4242
misceo start --ui-port 5242
misceo start --ui-host 127.0.0.1
misceo start --no-ui
```

## 7. 连接客户端

### macOS 或 Linux 上的 Claude Code

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:4141 \
ANTHROPIC_AUTH_TOKEN=misceo \
claude
```

### Windows PowerShell 上的 Claude Code

```powershell
$env:ANTHROPIC_BASE_URL = "http://127.0.0.1:4141"
$env:ANTHROPIC_AUTH_TOKEN = "misceo"
claude
```

当所选后端使用凭据注入时，该 token 只是占位符。使用透传认证时，客户端必须
提供实际兼容凭据。

## 8. 验证

发送两条正常请求。对于符合条件的结构化会话，首个可见回答使用受保护的强模型
路由，后续请求可以进入 cascade。

打开 `http://127.0.0.1:5141` 并查看 **Live traffic**，确认实际服务后端、
路由说明、状态和延迟均已出现。

在第二个终端运行：

```bash
curl http://127.0.0.1:4141/healthz
misceo status
```

健康响应只能证明本地监听已经启动；新增流量记录和会话状态才能证明客户端确实
正在使用 Misceo。

## 升级

```bash
npm install --global @misceo/cli@latest
```

替换二进制文件前先停止运行中的进程。阅读
[CHANGELOG.zh-CN.md](../CHANGELOG.zh-CN.md)，
重启后再次执行 `misceo doctor`。

## 卸载

```bash
npm uninstall --global @misceo/cli
```

卸载 npm 包不会删除工作目录、`.env` 或流量日志。请根据自己的数据策略单独归档
或删除这些文件。

## 后续阅读

- [配置端点、价格和保留策略](configuration.zh-CN.md)
- [理解路由与模型接管](routing-and-handoff.zh-CN.md)
- [查看隐私与数据存储](privacy-and-data.zh-CN.md)
- [排查常见故障](troubleshooting.zh-CN.md)
