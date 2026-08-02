# Troubleshooting

[简体中文](troubleshooting.zh-CN.md) · [Back to README](../README.md)

Start with the exact command, Misceo version, operating system, architecture,
and sanitized error output. Never share `.env` or unredacted traffic logs.

## The `misceo` command is missing

Confirm the npm global binary directory is on `PATH`:

```bash
npm prefix --global
npm list --global @misceo/cli
```

Reinstall without omitting optional dependencies:

```bash
npm uninstall --global @misceo/cli
npm install --global @misceo/cli
```

## The platform binary is missing

The top-level launcher uses an optional platform package. Do not use
`--omit=optional`, and check that your OS and architecture appear in
[Compatibility](compatibility.md).

Corporate npm mirrors must proxy scoped optional packages as well as
`@misceo/cli`.

## `doctor` reports a missing key

Add the named variable to `.env`. The backend is required because it is selected
by the default route, a rule, the cascade, or the judge.

Doctor does not validate the key with the provider. A passing result is not a
live authentication test.

## The proxy or dashboard port is already in use

Choose unused ports:

```bash
misceo start --port 4242 --ui-port 5242
```

Update `ANTHROPIC_BASE_URL` to match the proxy port.

## The dashboard returns `403 Forbidden`

Use `127.0.0.1` or `localhost`. For an intentional custom hostname, add the
hostname without a port to `MISCEO_UI_ALLOWED_HOSTS` and restart.

## An upstream request returns `404`

Check the endpoint and protocol pairing:

- Anthropic-schema base URLs normally omit `/v1`.
- OpenAI-schema gateways normally keep `/v1` and set
  `MISCEO_ZAI_PROTOCOL=openai`.

## The client bypasses Misceo

Confirm the client process received both environment variables and that the
base URL uses the active proxy port.

```bash
curl http://127.0.0.1:4141/healthz
misceo status
```

A healthy listener alone does not prove the client is using it. Confirm a new
row in Live traffic after sending a prompt.

## Cost shows tokens but no currency

Configure current pricing for every active backend. Cascade savings also need
prices for the try, escalation, and judge backends.

Misceo does not estimate missing usage or prices.

## Old conversations are absent

Rebuild the local index:

```bash
misceo logs reindex
```

Retention or explicit deletion cannot be undone by reindexing.

## Configuration changes have no effect

Stop and start Misceo again. Configuration is loaded only at startup.

## A conversation is split or reused incorrectly

Record the client name and version, whether the client was restarted, and the
sanitized session metadata shape. Do not post prompt text publicly.

Open a compatibility issue with the affected conversation IDs and timestamps.
Session grouping defects are treated as correctness and privacy-sensitive.

## A tool loop changes backend

Capture sanitized route metadata for the `tool_use`, `tool_result`, and next
assistant request. File a bug because an active tool loop should remain on its
opening backend.

## Get support

Read [SUPPORT.md](../SUPPORT.md) and choose the matching issue template.
Security or cross-user exposure must be reported privately through
[SECURITY.md](../SECURITY.md).
