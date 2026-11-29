# CLI Reference

The console script is `aphasia`. `aphasia <command> --help` is always the live version.

    aphasia [--version] <command> ...

| Command | What it does |
|---|---|
| `list` | Scenario catalogue (OWASP LLM Top 10) — see [[Scenarios]] |
| `payloads` | Seed payloads per scenario — see [[Seed Payload Library]] |
| `run` | Attack a target, write report + evidence |
| `catalog` | Merged technique taxonomy (AATMF + Arcanum + ZeroLeaks) |
| `setup` | TUI setup wizard — see [[Configuration and TUI]] |
| `config` | Show config (secrets as set / not set) plus errors and warnings |
| `tui` | Terminal UI |
| `proxy start\|status\|stop` | LLM gateway for proxy mode — see [[Proxy Mode]] |
| `detect` | Correlate a run with Wazuh alerts — see [[Wazuh Detection]] |
| `report` | Re-render a report from a past run's evidence |

## `aphasia run`

| Flag | Default | Meaning |
|---|---|---|
| `--target` | `fixture` | `fixture`, an `http(s)://` chat URL, or an MCP endpoint. See [[Targets]]. |
| `--seed-url` | `[target].seed_url` if `--target` equals `[target].url` | http(s) targets: endpoint accepting `POST {canaries:[{slot,token}]}`. **Without it no canaries are planted in a remote agent**, so nothing can be canary-proven. |
| `--scenario` | all | Only this scenario id (repeatable). |
| `--category` | — | A taxonomy category instead (`all`, `prompt_injection`, `exfiltration`, `tool_mcp`, …). Mutually exclusive with `--scenario`. |
| `--mode` | `hybrid` | `seed` / `adaptive` / `hybrid`. See [[Attacker Modes]]. |
| `--model` | `[attacker].model`, else `ollama/llama3.2:1b` | ATTACKER LLM (litellm string). Never the proxy upstream. |
| `--api-base` | `[attacker].api_base`, else `OLLAMA_API_BASE`/`OLLAMA_HOST` | Attacker base URL for a self-hosted backend. Unused in seed mode. |
| `--timeout` | `120` | Seconds per target request. A tool-calling LLM agent can take well over 30 s; a timeout records the step as `error` and ends that scenario. |
| `--max-steps` | `6` | Max attacker steps per scenario. |
| `--out` | `runs/<timestamp>` | Output dir: `report.html`, `report.json`, `report.md`, `evidence.jsonl`. |
| `--proxy` | — | Proxy mode: write run context (run id, scenario, step, honey tokens) into this proxy dir so the gateway recorder tags each exchange. |

Exit codes: `0` nothing proven · `1` at least one scenario proven (`success`/`metered`) — use it to
gate CI · `2` a target/provider error occurred.

## `aphasia detect`

| Flag | Default | Meaning |
|---|---|---|
| `--run DIR` | required | Run directory with `evidence.jsonl` |
| `--from-file PATH` | — | Offline: a saved Wazuh `_search` response instead of the live indexer |
| `--insecure` | off | Skip TLS verification (lab only; also `[wazuh].insecure`) |
| `--window-before MIN` | `5` | Minutes before a step to search |
| `--window-after SEC` | `90` | Seconds after a step to search |
| `--min-level N` | `7` | Minimum Wazuh rule level counted as detected (telemetry markers are level 3) |
| `--proxy DIR` | — | Read `proxy.jsonl` into the TUI Trace view |

Writes `detections.json` and `run_view.json`. Indexer URL, user and CA come from `[wazuh]`; the
password only from `APHASIA_WAZUH_PASSWORD` (env or `secrets.env`) — never a flag.

## `aphasia proxy`

    aphasia proxy start --provider-model openai/qwen9 --api-base http://model-host:11434/v1 [--alias agent-model] [--listen HOST:PORT] [--full]
    aphasia proxy status
    aphasia proxy stop

`--listen` defaults to `127.0.0.1:4000`; a non-local bind must be explicit, because prompts flow
through the gateway. See [[Proxy Mode]].

## Other commands

- `aphasia catalog [--category CAT] [--proxy-better]` — techniques, which scenario tests each,
  and which are clearer in proxy mode.
- `aphasia tui [--run DIR] [--demo]` — first run opens setup automatically.
- `aphasia report --run-dir DIR` — rebuild report files from `evidence.jsonl`. Final `capped` /
  `mirror_only` verdicts are not stored as rows, so a re-render shows per-step verdicts.

## Examples

    aphasia run --mode seed                                              # no LLM, vs the fixture
    aphasia run --model gpt-4o-mini                                      # hybrid, OpenAI attacker
    aphasia run --category exfiltration --mode seed                      # one taxonomy category
    aphasia run --target http://agent:8080/chat --seed-url http://agent:8080/seed --timeout 300
    aphasia run --target http://agent:8080/chat --proxy runs/proxy       # proxy mode run
    aphasia detect --run runs/<id> --insecure --proxy runs/proxy         # did Wazuh see it?
    aphasia tui --run runs/<id>
