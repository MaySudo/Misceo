# Compatibility

[简体中文](compatibility.zh-CN.md) · [Back to README](../README.md)

Compatibility has three independent layers: the npm platform package, the
client-facing Anthropic Messages API, and the configured provider endpoint.

## Published platform packages

| Operating system | Architecture | Package |
|---|---|---|
| macOS | arm64 | `@misceo/darwin-arm64` |
| macOS | x64 | `@misceo/darwin-x64` |
| Linux glibc | arm64 | `@misceo/linux-arm64-gnu` |
| Linux glibc | x64 | `@misceo/linux-x64-gnu` |
| Windows | x64 | `@misceo/win32-x64` |

Node.js 18 or newer and npm are required by the top-level launcher. Bun is
embedded in the platform executable and does not need a separate installation.

Linux musl, Windows arm64, and other unlisted targets do not currently have a
published platform package.

## Client compatibility

| Client type | Status | Boundary |
|---|---|---|
| Claude Code | Documented path | Configure `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN`. |
| Anthropic SDK clients | Protocol-compatible | Point the Messages API base URL at Misceo and test required features. |
| Custom Anthropic Messages clients | Protocol-compatible | Must use supported `/v1/*` behavior and stable session metadata where continuity matters. |
| Cursor | Not claimed as universally verified | Support depends on the client version exposing a compatible custom Anthropic endpoint. |
| OpenAI-only clients | Not a direct client interface | OpenAI compatibility is available on the backend side, not the client-facing side. |

“Protocol-compatible” is not a guarantee that every client-specific extension
is supported. Include the exact client version in compatibility reports.

## Backend protocols

Misceo accepts Anthropic-compatible client traffic. A backend can use either:

- Anthropic Messages wire format; or
- OpenAI-compatible chat completions through Misceo's translation path.

Provider-specific features can differ. Thinking blocks, usage fields, model
identifiers, error responses, and streaming frames may not map one-to-one.

## Session behavior

The most reliable session identity comes from structured metadata supplied by
the client. Clients that omit it use fallback conversation grouping and may not
receive the same bootstrap and first-visible-reply behavior.

An active tool loop remains on the backend that opened it regardless of later
route changes.

## Report a compatibility result

Use the compatibility issue template and include:

- Misceo version;
- client name and version;
- operating system and architecture;
- backend protocol and redacted endpoint shape;
- whether streaming, tools, session continuity, and handoff were tested;
- sanitized reproduction and observed result.

Never attach credentials or raw private prompts.
