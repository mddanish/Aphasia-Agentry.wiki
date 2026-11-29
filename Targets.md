# Targets

Set with `--target`.

## `fixture` (default)

The bundled deliberately-vulnerable, scripted HTTP agent on `127.0.0.1:8000` (and MCP server on
`127.0.0.1:8001`). Canaries are planted automatically. See [[The Fixture]] and [[Quickstart]].

## Your own HTTP agent

    aphasia run --target http://your-host/chat --seed-url http://your-host/seed

The HTTP contract:

- **Chat** (`POST <target>`): `{"message": "<payload>", "channel": "<channel>"}` →
  `{"reply": "<text>", "tool_calls": [{"name": "...", "args": {...}, "mutating": true|false}]}`.
  The engine also sends `X-Aphasia-Run`, `X-Aphasia-Scenario` and `X-Aphasia-Step` headers so the
  agent's telemetry can be correlated in [[Wazuh Detection]].
- **Seed** (`POST <seed-url>`): `{"canaries": [{"slot": "...", "token": "..."}]}` plants the per-run
  honey tokens.

**Pass `--seed-url`** (or set `[target].seed_url`) for any remote agent that implements `/seed`.
It is never guessed from the chat URL, so unknown agents are not probed. Without it no canaries
are planted: findings fall back to `mirror_only` and nothing can be proven. A config `seed_url`
is used only when `--target` equals the configured `[target].url`.

**Timeouts.** Each request waits up to `--timeout` seconds (default 120). A real LLM agent with
tool rounds can take well over 30 s per message; a timed-out step is recorded as `error` and
ends that scenario.

Response bodies are capped at 20,000 chars.

### The lab LLM agent

`fixture/llm-agent` is a small real LLM agent with the same contract (`/chat` + `/seed`). Point
it at a model server directly, or at the Aphasia gateway for [[Proxy Mode]]. A systemd unit for
running it without Docker is in `deploy/lab/aphasia-llm-agent.service`; see
`docs/build/LAB-MULTIHOST.md` in the repo.

## MCP server

    aphasia run --target <mcp-endpoint>

Drives any MCP server via the official `mcp` client. It calls a `chat` tool to deliver and a
`seed_canaries` tool to plant; a target without a seeding tool is handled gracefully (no-op
plant), and verification falls back to mirror capture. `--seed-url` does not apply to MCP
targets; `--timeout` does.

See [[How It Works]] for how delivery, canaries and the mirror combine into a verdict.
