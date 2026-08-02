# 隐私与数据

[English](privacy-and-data.md) · [返回 README](../README.zh-CN.md)

Misceo 是 local-first，而不是离线产品。路由进程与历史位于本地，模型推理仍由
配置选择的服务商完成。

## 服务商数据流

| 路由 | 会收到请求数据的服务商 |
|---|---|
| 直接或受保护路由 | 所选后端。 |
| 接受低成本候选的 cascade | 首次尝试后端，以及配置并执行的评审后端。 |
| 发生升级的 cascade | 首次尝试后端、可选评审后端和升级后端。 |
| 手动接管 | 应用安全约束后选中的后端。 |

评审模型接收有限视图，包括截断后的最近用户请求、可见候选答案和工具名称。只应
配置你信任其处理对应数据的服务商。

## 凭据

服务商密钥从环境变量读取，不会写入流量日志。使用注入模式时，Misceo 会在转发
请求前替换客户端凭据。

使用透传模式时，兼容的客户端认证会直接转发。快速开始中的占位 token 不适用于
透传模式。

保持 `.env` 私密，限制文件系统访问，禁止把它附加到 Issue。

## 本地流量日志

流量日志是保存在配置目录中的 append-only JSONL 文件，可能包含提示词、模型回答、
工具 metadata、路由决定、延迟、用量和成本信息。

超过 512,000 字符的单个字符串会被截断。截断不是隐私策略，低于该限制的敏感
内容仍然可能完整存在。

可以从保留日志重建搜索索引：

```bash
misceo logs reindex
```

## 保留与删除

基于天数和大小的自动保留需要主动配置：

```dotenv
MISCEO_LOG_MAX_DAYS=30
MISCEO_LOG_MAX_BYTES=2GB
```

先预览：

```bash
misceo logs prune --dry-run --max-days 30 --max-bytes 2GB
```

再执行：

```bash
misceo logs prune --max-days 30 --max-bytes 2GB
```

管理界面可以在进程运行时删除单个会话或全部历史。使用 CLI 删除前需要先停止代理：

```bash
misceo logs forget CONVERSATION_ID
```

卸载 npm 包不会删除 `.env` 或本地日志。

## 网络边界

代理与管理界面不认证本地客户端，默认监听 loopback。

必须对外暴露时，请增加可信认证、TLS、网络允许列表、监控和明确的数据保留策略。
禁止把管理界面直接发布到互联网。
