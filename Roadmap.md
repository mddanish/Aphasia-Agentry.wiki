# Roadmap

**Shipped (v0.2):** seed/adaptive/hybrid attacker, per-run canary proof, record-only mirror, the
full [[Scenarios|OWASP LLM Top 10]], HTTP (with `--seed-url`) and MCP targets, HTML/JSON/Markdown
report, sandbox-inert fixture and lab LLM agent, [[Proxy Mode]] (LLM gateway + recorder),
[[Wazuh Detection]] (`aphasia detect`, detected / silent / no-telemetry with gap fixes), the TUI
and setup wizard, and the merged technique catalog with category scans.

Planned / under consideration:

- **Run-scoped gateway trace.** `detect --proxy` currently reads the whole `proxy.jsonl`; limit the
  Trace to the run's time window or run id.
- **A `no telemetry` surface for LLM agents.** The lab LLM agent logs every tool call, so direct
  runs against it never yield `no telemetry`; an agent tool with no log source (outbound HTTP) would.
- **More SIEMs.** The correlation is Wazuh-only today.
- **More targets & connectors.** Richer MCP coverage, agent-framework adapters.
- **Continuous / CI mode.** Scheduling, retest, trend over time.
- **Agent attack graph.** Untrusted input → tools → identity/token reach → data/actions.

Ideas and contributions welcome — see [[Contributing]]. Releases:
https://github.com/mddanish/Aphasia-Agentry/releases
