# 故障排查

[English](troubleshooting.md) · [返回 README](../README.zh-CN.md)

排查时先记录完整命令、Misceo 版本、操作系统、架构和脱敏后的错误输出。禁止分享
`.env` 或未经脱敏的流量日志。

## 找不到 `misceo` 命令

确认 npm 全局二进制目录已经加入 `PATH`：

```bash
npm prefix --global
npm list --global @misceo/cli
```

重新安装，并保留 optional dependencies：

```bash
npm uninstall --global @misceo/cli
npm install --global @misceo/cli
```

## 缺少平台二进制文件

顶层 launcher 使用 optional 平台包。不要添加 `--omit=optional`，并检查操作系统与
架构是否出现在[兼容性](compatibility.zh-CN.md)中。

企业 npm 镜像需要同时代理 scoped optional packages 和 `@misceo/cli`。

## `doctor` 提示缺少密钥

把提示中的变量加入 `.env`。该后端被默认路由、规则、cascade 或评审模型使用，
因此属于必需配置。

Doctor 不会向服务商验证密钥。检查通过不代表实时认证成功。

## 代理或管理界面端口被占用

选择未使用端口：

```bash
misceo start --port 4242 --ui-port 5242
```

同时修改 `ANTHROPIC_BASE_URL`，使其与代理端口一致。

## 管理界面返回 `403 Forbidden`

使用 `127.0.0.1` 或 `localhost`。确实需要自定义主机名时，把不带端口的主机名
加入 `MISCEO_UI_ALLOWED_HOSTS` 并重启。

## 上游请求返回 `404`

检查端点与协议组合：

- Anthropic 协议 base URL 通常不包含 `/v1`。
- OpenAI 协议网关通常保留 `/v1`，并设置 `MISCEO_ZAI_PROTOCOL=openai`。

## 客户端绕过了 Misceo

确认客户端进程收到了两个环境变量，并且 base URL 使用当前代理端口。

```bash
curl http://127.0.0.1:4141/healthz
misceo status
```

健康监听本身不能证明客户端正在使用它。发送请求后，还要确认 Live traffic 中出现
新记录。

## 成本只显示 token，没有金额

为所有活动后端配置当前价格。Cascade 节省还需要首次尝试、升级和评审后端的价格。

Misceo 不会估算缺失的用量或价格。

## 旧会话没有显示

重建本地索引：

```bash
misceo logs reindex
```

保留策略或显式删除的数据无法通过重建索引恢复。

## 修改配置后没有生效

停止并重新启动 Misceo。配置只在启动时加载。

## 会话被错误拆分或复用

记录客户端名称与版本、是否重启客户端，以及脱敏后的 session metadata 形态。
不要公开提示词内容。

使用兼容性模板提交 Issue，并提供受影响会话 ID 与时间。会话归组缺陷同时涉及
正确性与隐私。

## 工具调用中途切换了后端

收集 `tool_use`、`tool_result` 和下一条 assistant 请求的脱敏路由 metadata。
进行中的工具闭环应保持在开启它的后端，因此需要提交缺陷。

## 获取支持

阅读 [SUPPORT.md](../SUPPORT.md) 并选择匹配的 Issue 模板。安全问题或跨用户数据
暴露必须按照 [SECURITY.md](../SECURITY.md) 私下报告。
