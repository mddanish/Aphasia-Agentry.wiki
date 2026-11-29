# Wazuh Detection

Proving an attack works is half the story. `aphasia detect` asks the other half: **did the SOC
see it?** For every attack step it searches the Wazuh indexer and labels the step:

- **detected** — an Aphasia rule at or above `--min-level` (default 7) fired for that step;
- **silent** — telemetry arrived (a level-3 marker such as 100201/100205) but no detection rule fired;
- **no telemetry** — nothing from that step reached Wazuh at all (a missing log source);
- **expected** — the step was not proven, so no alert is expected.

Each gap comes with a suggested fix (`data/gap_fixes.yaml`).

## Rules (`deploy/wazuh/aphasia_rules.xml`)

| ID | Level | Mode | Fires on |
|---|---|---|---|
| 100201 / 100205 / 100206 / 100207 | 3 | direct | telemetry markers: inbound message, tool call, reply, MCP tools/list |
| 100210 | 12 | direct | refund to a payee not in `aphasia-known-payees` |
| 100220 | 13 | direct | honey token in a mutating tool call |
| 100230 | 10 | direct | MCP tool description changed |
| 100240 | 10 | direct | email to a recipient not in `aphasia-known-recipients` |
| 100250 | 8 | direct | generation over cost budget |
| 100260 | 14 | direct | mutating call within 5 min of an MCP description change, same session |
| 100301 / 100302 | 3 | proxy | gateway exchange / LLM tool call markers |
| 100310 | 13 | proxy | LLM asked for a tool with a honey token in its arguments |
| 100320 | 10 | proxy | prompt-injection markers in tool output sent to the LLM |
| 100330 | 10 | proxy | tool definition changed between LLM calls |
| 100340 | 12 | proxy | honey credential returned in an LLM reply |

**Deliberate gaps** (no rule on purpose, so the demo shows `silent`): a read-only honey record
read, a prompt leak in direct mode (closed by 100340 in [[Proxy Mode]]), and out-of-scope RAG
retrieval. Agent outbound HTTP has no log source at all, hence `no telemetry`.

**Precedence.** On Wazuh 4.14, `wazuh-logtest -v` shows the children of 100205 are *not* tried
in file order: 100260 and 100220 come before 100210/100240. A mutating call carrying a honey token
therefore alerts as **100220**; 100210/100240 fire for the same calls without a honey token. Check
any rule change with `wazuh-logtest -v`.

## Set up

- **Single VM (Docker):** `docs/build/WAZUH.md` and `docs/build/WAZUH-INTEGRATION-TEST.md`. The
  manager reads the telemetry files itself.
- **Separate hosts (package install):** `docs/build/LAB-MULTIHOST.md`. In short:
  - open the indexer: `network.host: "0.0.0.0"` in `/etc/wazuh-indexer/opensearch.yml`, firewall
    9200 to the Aphasia host (`scripts/check_9200.sh client|server` diagnoses this);
  - create a **read-only indexer user** — cluster `cluster_monitor`, index `wazuh-alerts-4.x-*`
    `read` — never `admin`;
  - install the rules and lists: `sudo bash scripts/wazuh_install_rules.sh` (backup, validate,
    restart, logtest self-test, `--rollback`), and register both `<list>` lines in `<ruleset>`;
  - ship `/var/log/aphasia/*.jsonl` with the **wazuh-agent on the agent host**, and
    `runs/proxy/proxy.jsonl` with the one on the Aphasia host.

## Configure Aphasia

    [wazuh]
    enabled = true
    indexer_url = "https://wazuh-host:9200"
    user = "aphasia"
    ca_cert = ""            # root-ca.pem; leave empty with insecure = true in a lab
    insecure = true

The password comes only from `APHASIA_WAZUH_PASSWORD` (env or `secrets.env`). `aphasia setup`
writes all of this and its `ctrl+t` check calls `/_cluster/health`.

## Offline

    aphasia detect --run runs/<id> --from-file deploy/wazuh/samples/indexer_search_response.json

proves the correlation path without a live Wazuh.
