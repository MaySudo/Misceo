# Misceo

**English** · [简体中文](README.zh-CN.md)

[![npm version](https://img.shields.io/npm/v/%40misceo%2Fcli?label=version)](https://www.npmjs.com/package/@misceo/cli)
![License](https://img.shields.io/badge/license-FSL--1.1--ALv2-green)
![Bun](https://img.shields.io/badge/Bun-1.2+-white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)

**Smart AI Gateway for Anthropic-compatible clients**<br>
Lower-cost models first. Intelligent judge. Automatic escalation to stronger models when needed.

Runs locally. Balances model cost and answer quality.

---

### Highlights

- Cost-effective routing with quality guardrails
- Local proxy + elegant dashboard
- Full traffic history & cost tracking
- Preserves conversation continuity and tool calls
- Supports Claude Code, Cursor, and other Anthropic clients
- Multiple modes: `quality-first` | `balanced` | `savings-first`

---

### Quick Start (5 minutes)

**Install and start:**

```bash
npm install --global @misceo/cli
mkdir my-misceo && cd my-misceo
misceo init --mode balanced
# Add your provider credentials to .env, then:
misceo doctor
misceo start
```

**Connect Claude Code:**

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:4141 \
ANTHROPIC_AUTH_TOKEN=misceo \
claude
```

Dashboard: http://127.0.0.1:5141

---

### Routing Modes

| Mode            | Behavior                                      | Recommended for      |
|-----------------|-----------------------------------------------|----------------------|
| quality-first   | Always escalate on judge failure              | Maximum quality      |
| balanced        | Use judge when available (default)            | Most users           |
| savings-first   | Structural check only, no judge               | Maximum savings      |

---

### Useful Commands

```bash
misceo doctor          # Validate config
misceo status          # Current state
misceo cost            # Cost & savings report
misceo handoff zai     # Manual backend switch
```
