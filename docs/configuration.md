# Configuration

[简体中文](configuration.zh-CN.md) · [Back to README](../README.md)

`misceo init` creates a concise `.env`. Keep it private and restart Misceo after
changing it because configuration is loaded at startup.

## Starter configuration

A balanced setup contains the routing pair and judge defaults:

```dotenv
ANTHROPIC_API_KEY=
ZAI_API_KEY=
MISCEO_CASCADE_TRY=zai
MISCEO_CASCADE_ESCALATE_TO=anthropic
MISCEO_CASCADE_MODE=balanced
MISCEO_JUDGE_BACKEND=zai
MISCEO_JUDGE_MODEL=glm-4.5-air
```

Use provider and model identifiers that are valid for your endpoints.

## Common variables

| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | Credential for the built-in Anthropic backend. |
| `ZAI_API_KEY` | Credential for the built-in Z.AI backend. |
| `MISCEO_ANTHROPIC_BASE_URL` | Anthropic-schema endpoint without a trailing `/v1`. |
| `MISCEO_ZAI_BASE_URL` | Z.AI or compatible gateway endpoint. |
| `MISCEO_ZAI_PROTOCOL` | `anthropic` or `openai` wire format. |
| `MISCEO_DEFAULT_BACKEND` | Fallback when no protected route, rule, or cascade applies. |
| `MISCEO_CASCADE_TRY` | First cascade backend. |
| `MISCEO_CASCADE_ESCALATE_TO` | Strong backend used for escalation. |
| `MISCEO_CASCADE_MODE` | `quality-first`, `balanced`, or `savings-first`. |
| `MISCEO_CASCADE_STICKY_TURNS` | Fresh turns kept on the strong backend after escalation. |
| `MISCEO_JUDGE_BACKEND` | Backend that evaluates a candidate. |
| `MISCEO_JUDGE_MODEL` | Model used by the judge backend. |
| `MISCEO_JUDGE_THRESHOLD` | Escalate below this score; default `6` out of `10`. |
| `MISCEO_PORT` | Proxy port; default `4141`. |
| `MISCEO_UI_PORT` | Dashboard port; default `5141`. |
| `MISCEO_LOG_DIR` | Local traffic-log directory; default `logs`. |
| `MISCEO_LOG_MAX_DAYS` | Optional maximum history age. |
| `MISCEO_LOG_MAX_BYTES` | Optional maximum history size, such as `2GB`. |

Advanced installations can define complete backend maps and routing rules with
`MISCEO_BACKENDS` and `MISCEO_ROUTING_RULES` JSON values.

## Endpoint conventions

Anthropic-schema backends append `/v1/messages` to their base URL. Do not add
`/v1` to `MISCEO_ANTHROPIC_BASE_URL` unless your provider explicitly requires a
different convention.

An OpenAI-schema gateway normally keeps `/v1` in its base URL:

```dotenv
MISCEO_ZAI_BASE_URL=http://127.0.0.1:8317/v1
MISCEO_ZAI_PROTOCOL=openai
```

In that mode, Misceo translates between the Anthropic client-facing protocol
and the OpenAI-compatible backend protocol.

## Authentication modes

Credential injection replaces the client credential with the provider key
held in the environment. This is the mode assumed by the common
`ANTHROPIC_AUTH_TOKEN=misceo` example.

Passthrough forwards compatible client authentication instead. Do not use a
placeholder token for a passthrough backend.

API keys are not written to traffic logs. They remain sensitive process and
file data, so protect `.env` and restrict its permissions.

## Pricing

Misceo can track tokens without prices. Cost and savings require current prices
for every participating backend, including the judge.

```dotenv
MISCEO_ANTHROPIC_PRICING={"inputPerMTok":3,"outputPerMTok":15}
MISCEO_ZAI_PRICING={"inputPerMTok":0.6,"outputPerMTok":2.2}
```

These values are format examples, not current provider prices. Copy current
rates from each provider and record the date and region used.

```bash
misceo cost
misceo cost --since 7
misceo cost --json
```

Missing usage or pricing is reported instead of silently estimated.

## Listener safety

The proxy and dashboard default to `127.0.0.1`. Keep both listeners on loopback
unless a trusted authentication and network boundary is placed in front.

```dotenv
MISCEO_PORT=4141
MISCEO_UI_PORT=5141
MISCEO_UI_HOST=127.0.0.1
```

The dashboard has no built-in user login.

## Retention

Retention is opt-in:

```dotenv
MISCEO_LOG_MAX_DAYS=30
MISCEO_LOG_MAX_BYTES=2GB
```

Preview and apply CLI maintenance:

```bash
misceo logs prune --dry-run --max-days 30 --max-bytes 2GB
misceo logs prune --max-days 30 --max-bytes 2GB
```

Read [Privacy and data](privacy-and-data.md) before choosing a retention policy.
