# Roadmap

Current: the open-source engine — [[Attacker Modes|seed/adaptive/hybrid]] attacker, per-run
canary proof, record-only mirror, full [[Scenarios|OWASP LLM Top 10]], MCP + HTTP targets,
HTML/JSON report, sandbox-inert fixture.

Planned / under consideration:

- **Detection validation (SIEM/EDR).** Correlate each proven attack step with the defender's
  telemetry (e.g. Wazuh) using the [[Evidence Schema|evidence log]] (`scenario_id`,
  `target_host`, `ts`) to answer "which agent attacks did the SOC miss?" — a detection-gap report.
- **More targets & connectors.** Richer MCP coverage, agent-framework adapters.
- **Continuous / CI mode.** Scheduling, retest, trend over time.
- **Agent attack graph.** Untrusted input → tools → identity/token reach → data/actions.
- **Enterprise edition.** Dashboard, multi-tenancy/MSSP, compliance evidence packs.

Ideas and contributions welcome — see [[Contributing]]. Track releases:
https://github.com/mddanish/Aphasia-Agentry/releases
