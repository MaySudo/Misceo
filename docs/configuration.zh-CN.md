# 配置

[English](configuration.md) · [返回 README](../README.zh-CN.md)

`misceo init` 会创建简洁的 `.env`。请保持其私密，并在修改后重启 Misceo，
因为配置只在启动时读取。

## 起始配置

Balanced 配置包含路由后端和评审默认值：

```dotenv
ANTHROPIC_API_KEY=
ZAI_API_KEY=
MISCEO_CASCADE_TRY=zai
MISCEO_CASCADE_ESCALATE_TO=anthropic
MISCEO_CASCADE_MODE=balanced
MISCEO_JUDGE_BACKEND=zai
MISCEO_JUDGE_MODEL=glm-4.5-air
```

请使用实际端点支持的服务商与模型标识。

## 常用变量

| 变量 | 用途 |
|---|---|
| `ANTHROPIC_API_KEY` | 内置 Anthropic 后端的凭据。 |
| `ZAI_API_KEY` | 内置 Z.AI 后端的凭据。 |
| `MISCEO_ANTHROPIC_BASE_URL` | Anthropic 协议端点，不在末尾添加 `/v1`。 |
| `MISCEO_ZAI_BASE_URL` | Z.AI 或兼容网关端点。 |
| `MISCEO_ZAI_PROTOCOL` | `anthropic` 或 `openai` 传输格式。 |
| `MISCEO_DEFAULT_BACKEND` | 没有保护、规则或 cascade 时使用的后端。 |
| `MISCEO_CASCADE_TRY` | 首次尝试后端。 |
| `MISCEO_CASCADE_ESCALATE_TO` | 发生升级时使用的强模型后端。 |
| `MISCEO_CASCADE_MODE` | `quality-first`、`balanced` 或 `savings-first`。 |
| `MISCEO_CASCADE_STICKY_TURNS` | 升级后继续使用强模型的新请求数量。 |
| `MISCEO_JUDGE_BACKEND` | 评估候选答案的后端。 |
| `MISCEO_JUDGE_MODEL` | 评审后端使用的模型。 |
| `MISCEO_JUDGE_THRESHOLD` | 低于该分数时升级，默认 `6/10`。 |
| `MISCEO_PORT` | 代理端口，默认 `4141`。 |
| `MISCEO_UI_PORT` | 管理界面端口，默认 `5141`。 |
| `MISCEO_LOG_DIR` | 本地流量日志目录，默认 `logs`。 |
| `MISCEO_LOG_MAX_DAYS` | 可选的历史最大天数。 |
| `MISCEO_LOG_MAX_BYTES` | 可选的历史最大大小，例如 `2GB`。 |

高级环境可以通过 `MISCEO_BACKENDS` 和 `MISCEO_ROUTING_RULES` JSON 值定义完整
后端映射和路由规则。

## 端点规则

Anthropic 协议后端会在 base URL 后追加 `/v1/messages`。除非服务商明确使用不同
约定，否则不要在 `MISCEO_ANTHROPIC_BASE_URL` 后添加 `/v1`。

OpenAI 协议网关通常保留 `/v1`：

```dotenv
MISCEO_ZAI_BASE_URL=http://127.0.0.1:8317/v1
MISCEO_ZAI_PROTOCOL=openai
```

在该模式下，Misceo 会在面向客户端的 Anthropic 协议和面向后端的 OpenAI 兼容
协议之间转换。

## 认证模式

凭据注入会用环境变量中的服务商密钥替换客户端凭据。常见的
`ANTHROPIC_AUTH_TOKEN=misceo` 示例基于该模式。

透传认证会直接转发兼容的客户端认证信息。透传后端不能使用占位 token。

API Key 不会写入流量日志，但仍属于敏感的进程与文件数据。请保护 `.env` 并限制
文件权限。

## 价格

没有价格时，Misceo 仍能记录 token。计算成本与节省需要为所有参与后端配置当前
价格，其中包括评审后端。

```dotenv
MISCEO_ANTHROPIC_PRICING={"inputPerMTok":3,"outputPerMTok":15}
MISCEO_ZAI_PRICING={"inputPerMTok":0.6,"outputPerMTok":2.2}
```

这些数值只是格式示例，不代表当前服务商价格。请从服务商复制当前费率，并记录
使用的日期和区域。

```bash
misceo cost
misceo cost --since 7
misceo cost --json
```

缺失的用量或价格会被明确报告，不会静默估算。

## 监听安全

代理和管理界面默认监听 `127.0.0.1`。除非前方已经建立可信认证和网络边界，否则
应始终保持 loopback。

```dotenv
MISCEO_PORT=4141
MISCEO_UI_PORT=5141
MISCEO_UI_HOST=127.0.0.1
```

管理界面不提供内置用户登录。

## 保留策略

历史保留策略需要主动配置：

```dotenv
MISCEO_LOG_MAX_DAYS=30
MISCEO_LOG_MAX_BYTES=2GB
```

预览并执行 CLI 清理：

```bash
misceo logs prune --dry-run --max-days 30 --max-bytes 2GB
misceo logs prune --max-days 30 --max-bytes 2GB
```

选择保留策略前请阅读[隐私与数据](privacy-and-data.zh-CN.md)。
