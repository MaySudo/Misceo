# Privacy and data

[简体中文](privacy-and-data.zh-CN.md) · [Back to README](../README.md)

Misceo is local-first, not offline. The routing process and history are local;
model inference still occurs at the providers selected by your configuration.

## Provider data flow

| Route | Providers receiving request data |
|---|---|
| Direct or protected route | The selected backend. |
| Accepted lower-cost cascade | The try backend and the judge, if configured and used. |
| Escalated cascade | The try backend, optional judge, and escalation backend. |
| Manual handoff | The selected backend after safety constraints are applied. |

A judge receives a bounded view containing the capped latest user turn, visible
candidate answer, and tool names. Only configure providers you trust for the
data they may receive.

## Credentials

Provider keys are read from environment variables and are not written to
traffic logs. In injection mode, Misceo replaces the client credential before
forwarding the request.

In passthrough mode, compatible client authentication is forwarded. The
placeholder token shown in the quick start is not suitable for passthrough.

Keep `.env` private, restrict filesystem access, and never attach it to an
issue.

## Local traffic logs

Traffic logs are append-only JSONL files in the configured log directory. They
may contain prompts, model responses, tool metadata, routing decisions,
latency, usage, and cost information.

Individual strings larger than 512,000 characters are truncated. Truncation is
not a privacy policy; sensitive content can still be present below that limit.

The searchable history index can be rebuilt from retained logs:

```bash
misceo logs reindex
```

## Retention and deletion

Automatic age and size retention are opt-in:

```dotenv
MISCEO_LOG_MAX_DAYS=30
MISCEO_LOG_MAX_BYTES=2GB
```

Preview before pruning:

```bash
misceo logs prune --dry-run --max-days 30 --max-bytes 2GB
```

Apply the policy:

```bash
misceo logs prune --max-days 30 --max-bytes 2GB
```

The dashboard can delete one conversation or all history while the process is
running. For CLI deletion, stop the proxy first:

```bash
misceo logs forget CONVERSATION_ID
```

Uninstalling the npm package does not remove `.env` or local logs.

## Network boundary

The proxy and dashboard do not authenticate local clients. They bind to
loopback by default.

If either listener must be exposed, add trusted authentication, TLS, network
allowlists, monitoring, and a documented retention policy. Do not publish the
dashboard directly to the internet.
