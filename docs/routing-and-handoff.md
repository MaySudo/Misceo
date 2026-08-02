# Routing and handoffs

[简体中文](routing-and-handoff.zh-CN.md) · [Back to README](../README.md)

Misceo routes agent conversations, not only isolated API calls. It combines
pre-generation route protection with post-generation answer checks.

## Core terms

| Term | Meaning |
|---|---|
| Backend | A configured provider endpoint and model mapping. |
| Strong backend | The backend used for protected or escalated answers. |
| Try backend | The lower-cost backend that makes the first cascade attempt. |
| Structural gate | Deterministic validation of upstream success and answer shape. |
| Judge | Optional model that scores a visible candidate. |
| Pin | Temporary routing state that keeps fresh turns on one backend. |
| Handoff | A controlled transition between model families. |

## Decision precedence

The following constraints take precedence over the normal cascade:

1. An explicit backend override on the request.
2. Ownership of an open tool loop.
3. An active escalation pin.
4. A matching deterministic routing rule.
5. Protection of the first visible request in an eligible structured session.
6. A manual handoff selected by the operator.
7. The cascade and its selected mode.
8. The configured default backend.

This order prevents a cost policy from overriding a correctness boundary.

## Session identity

Claude Code can include a session identifier in request metadata. Misceo uses
that structured identifier when available and keeps bootstrap, title, and
interactive traffic from the same launch together.

Clients without structured metadata use a conservative fallback identity.
Results can be less precise, so compatibility claims should identify the client
and version used for testing.

Machine-generated launch and title requests do not consume the first visible
reply protection. Protection is committed only after a successful response.

## Cascade

For an eligible request:

1. `MISCEO_CASCADE_TRY` generates a complete candidate.
2. Network and upstream failures escalate immediately.
3. The structural gate validates answer shape and tool calls.
4. A configured judge may evaluate the visible answer.
5. A passing candidate is served, or `MISCEO_CASCADE_ESCALATE_TO` regenerates
   the answer.
6. An escalation pin keeps later fresh turns on the strong backend. The default
   is three turns.

Only the selected answer is returned to the client. Discarded attempts remain
visible in the local audit and cost ledger.

## Structural gate

The structural gate is deterministic and does not require another model call.
It rejects conditions such as:

- upstream network or HTTP failure;
- output with neither visible text nor a tool call;
- a tool call without a usable name;
- tool arguments that cannot be parsed.

Passing the gate means the response is structurally usable. It is not a proof
that the answer is factually correct or equal to a stronger model.

## Judge modes

| Mode | Candidate passes structure | Judge failure |
|---|---|---|
| `quality-first` | Ask the configured judge. | Escalate. |
| `balanced` | Ask the judge when configured. | Serve the structurally valid candidate. |
| `savings-first` | Skip the judge. | Not applicable. |

The judge sees a bounded view: the latest user turn, visible candidate, and
tool names. It does not receive the entire hidden state of either model.

Tool-call candidates skip judging by default because the structural gate has
already validated the call and the tool result has not yet happened.

## Tool-loop ownership

An active agent loop can span several protocol messages:

```text
assistant tool_use -> client executes tool -> user tool_result -> assistant continuation
```

Moving that sequence between model families can violate provider-specific
invariants. The backend that opens the loop therefore keeps ownership until it
is complete.

Manual handoff and cascade policy wait behind this constraint.

## Cross-model transcript handling

Model families can disagree about thinking signatures, cache annotations,
model identifiers, and acceptable message shapes. Misceo keeps an ownership
map and applies compatibility handling only at a family boundary.

This handling preserves the user-visible conversation while avoiding the
forwarding of provider-specific metadata that another family may reject.

## Manual handoff

```bash
misceo handoff zai
misceo handoff anthropic
```

The selected backend becomes the direct route for the next eligible request.
Protected routes and open tool loops still take precedence.

Inspect current state with:

```bash
misceo status
```

## Observability

Completed cascade responses normally include `x-misceo-cascade` with the
attempted backend, gate outcome, and serving backend. Other response metadata
identifies the serving backend and upstream model when available.

The dashboard records each attempt separately with route reason, status,
latency, usage, and judge information. Provider behavior can still prevent
some usage or model metadata from being reported.
