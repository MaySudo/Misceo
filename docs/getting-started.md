# Getting started

[简体中文](getting-started.zh-CN.md) · [Back to README](../README.md)

This guide installs the published binary, creates a private configuration,
connects Claude Code, and verifies that traffic is passing through Misceo.

## 1. Check the platform

You need Node.js 18 or newer and npm. The installed platform executable already
contains its runtime and the management UI.

Published packages support macOS arm64/x64, Linux glibc arm64/x64, and Windows
x64. Linux musl distributions are not currently listed as supported npm
targets.

## 2. Install

```bash
npm install --global @misceo/cli
```

Do not use `--omit=optional`. The launcher selects a platform-specific binary
from the package's optional dependencies.

Confirm the command is available:

```bash
misceo doctor
```

Without a configuration, `doctor` may report missing settings. That still
confirms the launcher was found.

## 3. Create a private working directory

macOS, Linux, or PowerShell:

```bash
mkdir my-misceo
cd my-misceo
misceo init --mode balanced
```

`misceo init` creates `.env` with private file permissions where supported. It
refuses to overwrite an existing file unless `--force` is explicitly supplied.

Available presets:

```bash
misceo init --mode quality-first
misceo init --mode balanced
misceo init --mode savings-first
```

Run only one preset in a new directory. Use `--output PATH` when the env file
must live elsewhere.

## 4. Add provider credentials

Open `.env` and add credentials for the enabled backends:

```dotenv
ANTHROPIC_API_KEY=your-anthropic-key
ZAI_API_KEY=your-zai-key
```

Do not commit, share, or paste the file into an issue.

## 5. Validate

```bash
misceo doctor
```

Doctor checks runtime, configuration shape, required key presence, endpoint
format, listener safety, and pricing coverage. It does not contact providers,
validate credentials, or prove that a model is currently available.

Warnings about missing pricing do not prevent startup. Configuration errors do.

## 6. Start

```bash
misceo start
```

The command runs in the foreground and prints both local addresses:

- Proxy: `http://127.0.0.1:4141`
- Dashboard: `http://127.0.0.1:5141`

Keep the terminal open. Press `Ctrl+C` to stop gracefully and flush the current
traffic log.

Useful listener options:

```bash
misceo start --port 4242
misceo start --ui-port 5242
misceo start --ui-host 127.0.0.1
misceo start --no-ui
```

## 7. Connect a client

### Claude Code on macOS or Linux

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:4141 \
ANTHROPIC_AUTH_TOKEN=misceo \
claude
```

### Claude Code on Windows PowerShell

```powershell
$env:ANTHROPIC_BASE_URL = "http://127.0.0.1:4141"
$env:ANTHROPIC_AUTH_TOKEN = "misceo"
claude
```

The token is a placeholder when the selected backend uses credential injection.
With passthrough authentication, the client must provide a real compatible
credential instead.

## 8. Verify

Send two normal prompts. For an eligible structured session, the first visible
answer uses the protected strong route and a later prompt can exercise the
cascade.

Open `http://127.0.0.1:5141` and inspect **Live traffic**. Confirm that the
serving backend, route note, status, and latency are present.

In a second terminal:

```bash
curl http://127.0.0.1:4141/healthz
misceo status
```

The health response proves the local listener is running. The traffic row and
session state prove the client is actually using it.

## Update

```bash
npm install --global @misceo/cli@latest
```

Stop the running process before replacing the binary. Review
[CHANGELOG.md](../CHANGELOG.md), then restart and run `misceo doctor` again.

## Uninstall

```bash
npm uninstall --global @misceo/cli
```

Uninstalling the package does not delete the working directory, `.env`, or
traffic logs. Remove or archive those files separately according to your data
policy.

## Next steps

- [Configure endpoints, pricing, and retention](configuration.md)
- [Understand routing and model handoffs](routing-and-handoff.md)
- [Review privacy and data storage](privacy-and-data.md)
- [Troubleshoot common failures](troubleshooting.md)
