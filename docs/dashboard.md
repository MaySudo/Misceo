# Dashboard

[简体中文](dashboard.zh-CN.md) · [Back to README](../README.md)

The management UI is embedded in every published platform executable. Starting
Misceo from another directory does not require separate UI assets.

## Open the UI

```bash
misceo start
```

The default address is `http://127.0.0.1:5141`.

Start headless or change the listener:

```bash
misceo start --no-ui
misceo start --ui-host 127.0.0.1 --ui-port 6141
```

## Live state

The dashboard shows configured backends, routing posture, active sessions,
manual handoffs, escalation pins, and model-family ownership segments.

Live traffic records identify the serving backend, upstream model when
reported, route or cascade reason, status, latency, token usage, and judge
result when a judge ran.

## Cost fields

Cost fields distinguish:

- the answer served to the client;
- discarded lower-cost attempts;
- interrupted streams;
- judge calls;
- configured strong-only baseline;
- calculated savings when all required pricing is available.

Missing provider usage or price data is surfaced as incomplete. Misceo does not
silently invent a monetary estimate.

## Conversation history

History is searchable and paginated. A conversation view groups traffic by
session identity and shows the routing path across requests.

The UI can delete one conversation or all recorded history. Deletion is
permanent, so confirm the selected scope before continuing.

## Exposure safety

The dashboard does not provide a user login. Loopback binding is the default
security boundary.

Never bind it to an untrusted interface without authentication, TLS, and
network access controls in front. Traffic rows may contain sensitive prompts
and responses.

If a custom hostname returns `403 Forbidden`, configure the hostname without a
port in `MISCEO_UI_ALLOWED_HOSTS` and restart Misceo.
