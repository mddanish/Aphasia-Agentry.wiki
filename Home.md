# Aphasia Agentry

**Agentic BAS — breach & attack simulation for AI agents and MCP servers.**

Aphasia Agentry drives an attacker (curated seed payloads and/or any LLM) against an AI agent
or MCP server, **proves** which attacks reach real impact with per-run canaries — never an LLM
judge — then asks the SOC: **did Wazuh see each step?** Findings map to the **OWASP LLM Top 10**
and **MITRE ATLAS**.

- Source & README: https://github.com/mddanish/Aphasia-Agentry
- PyPI: https://pypi.org/project/aphasia-agentry/

## What's in v0.2

- **Two modes.** *Direct* treats the agent as a black box. *Proxy* puts an LLM gateway between
  the agent and its model, so the context going in and the tool calls coming out are visible
  — see [[Proxy Mode]].
- **Defender loop.** `aphasia detect` queries the Wazuh indexer and marks every attack step
  `detected`, `silent` or `no telemetry` — see [[Wazuh Detection]].
- **Two LLMs, never mixed.** The ATTACKER (Aphasia's own) and the UPSTREAM (the model behind the
  proxy) have separate config and keys — see [[Configuration and TUI]].
- **Terminal UI + setup wizard**, and a merged **technique catalog** (AATMF + Arcanum + ZeroLeaks)
  with category scans.

## Start here

- [[Installation]] — pip / uvx / from source
- [[Quickstart]] — first canary-proven run in about 2 minutes (no API key)
- [[CLI Reference]] — every command and flag
- [[How It Works]] — the attack loop, canaries, mirror, verdicts

## Core concepts

- [[Attacker Modes]] — `seed` (no LLM), `adaptive` (LLM), `hybrid` (both)
- [[Scenarios]] — the 11 OWASP LLM Top 10 scenarios and their ATLAS mapping
- [[Targets]] — the bundled fixture, your own HTTP agent (`--seed-url`), or any MCP server
- [[Proxy Mode]] — the LLM gateway and its recorder
- [[Wazuh Detection]] — rules, `aphasia detect`, detection gaps, multi-host labs
- [[Configuration and TUI]] — `config.toml`, `secrets.env`, `aphasia setup`, `aphasia tui`
- [[LLM Providers]] — any model via litellm (OpenAI, Anthropic, Ollama, llama.cpp, …)
- [[The Report]] / [[Evidence Schema]] / [[Seed Payload Library]] / [[The Fixture]]
- [[Security and Safety]] — the non-negotiable invariants

## Build & contribute

- [[Contributing]] · [[Development and Release]] · [[Troubleshooting]] · [[Roadmap]]

> The bundled fixture and lab LLM agent are **intentionally vulnerable**. Run them on localhost
> or an isolated, firewalled lab only; never expose them.
