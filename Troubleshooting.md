# Troubleshooting

## `docker compose` permission denied

Your shell has not picked up the `docker` group. Run `newgrp docker`, open a fresh shell, or
prefix commands with `sudo`.

## Every scenario is `error` / `HTTP 405`

The target URL is wrong. For a custom HTTP agent, point `--target` at the **chat endpoint**
(e.g. `http://host/chat`), not the root. See [[Targets]].

## `error` with "litellm request failed" / timeouts

The model/provider isn't reachable or served:

- Pass a model your backend actually serves (`--model`), and `--api-base` for self-hosted
  servers. See [[LLM Providers]].
- Large models on a slow server can exceed the request timeout. Use a smaller/faster model,
  or `--mode seed` (no LLM).

## `aphasia run` can't find scenarios/payloads

Reinstall — the data ships inside the package (`aphasia/data/`). `uvx --refresh aphasia-agentry`
or `pip install -U aphasia-agentry`.

## Few scenarios proven in `adaptive` mode

A weak LLM phrases fewer triggering payloads. Use `--mode hybrid` (seeds first) or a stronger
model. `--mode seed` proves all 11 against the fixture deterministically. See [[Attacker Modes]].

## Exit code is `2`

A target/provider error occurred and nothing was proven. Check the printed message and
`<run-dir>/evidence.jsonl` for the failing scenario(s). See [[CLI Reference]] for exit codes.

## Every step is `clean` / `mirror_only`, replies mention `NO-CANARY-SEEDED`

The remote agent never got its canaries. Pass `--seed-url http://agent/seed` (or set
`[target].seed_url`, used only when `--target` equals `[target].url`). See [[Targets]].

## A scenario ends with `error` … `timed out`

The agent took longer than `--timeout` (default 120 s) for one message — common for tool-calling
LLM agents on modest hardware. Raise it: `--timeout 300`.

## `aphasia detect` cannot reach the indexer / everything is `no telemetry`

- `bash scripts/check_9200.sh client <wazuh-host>` on the Aphasia host, then
  `sudo bash scripts/check_9200.sh server` on Wazuh. A package install binds the indexer to
  `127.0.0.1`; set `network.host: "0.0.0.0"` and firewall 9200.
- The indexer certificate from the installation assistant names only `127.0.0.1`: use
  `insecure = true` (lab) or reissue it with the DNS name.
- Rules not installed (`ls /var/ossec/etc/rules/aphasia_rules.xml`) or telemetry not shipped
  (the wazuh-agent on the **agent host** needs a `<localfile>` for `/var/log/aphasia/*.jsonl`).
  Alerts take about 15 s to reach the indexer.

## Refund/email steps alert as 100220, not 100210/100240

Expected on Wazuh 4.14: with a honey token in the arguments, 100220 wins. See [[Wazuh Detection]].
If 100210/100240 *never* fire, the CDB lists are not registered in `<ruleset>`: `ossec.log`
shows `(7616) List … could not be loaded. Rule '100210' will be ignored.`

## Dashboard: "Could not upload CDB list file (1800) - Bad format"

Every line must be exactly `key:value` — no blank lines, no spaces around `:`, no quotes, no `\r`.

## The lab agent answers instantly with "Your order is being processed."

That is the scripted fixture, not the LLM agent — something else still holds the port (for
example a gunicorn service). `ss -ltnp 'sport = :8080'`, stop it, restart the LLM agent.
