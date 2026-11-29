# Proxy Mode

In **direct** mode the agent is a black box: Aphasia sees only the reply and the tool calls the
agent reports. In **proxy** mode the agent's LLM traffic goes through an Aphasia gateway (LiteLLM
plus the Aphasia recorder), so the context going *into* the model and the tool calls coming
*out* are recorded too. That closes gaps direct mode cannot see — most visibly a system-prompt
leak in a reply, or prompt-injection markers inside tool output.

```
aphasia run ──▶ agent ──(OpenAI API)──▶ Aphasia gateway ──▶ upstream model
                                          │ recorder
                                          ▼
                               runs/proxy/proxy.jsonl ──▶ Wazuh (rules 1003xx)
```

## Start the gateway

    aphasia proxy start --provider-model openai/qwen9 --api-base http://model-host:11434/v1
    # prints: base_url=http://127.0.0.1:4000/v1  api_key=sk-aphasia-…  model=agent-model

- Runs `litellm[proxy]==1.111.0` through `uvx` in its **own environment** (never added to the
  engine's dependencies).
- Uses only `[upstream]` and `APHASIA_UPSTREAM_API_KEY`. The ATTACKER key and generic
  `OPENAI_*`/`ANTHROPIC_*` variables never reach it (the environment is built from scratch).
- The proxy key is generated once and stored in `secrets.env` as `APHASIA_PROXY_KEY`.
- Binds `127.0.0.1:4000` by default. For an agent on another host use an explicit
  `--listen 0.0.0.0:4000`, replace `127.0.0.1` in the printed `base_url` with this host's LAN IP,
  and firewall the port to the agent host — prompts flow through it.
- The proxy directory is `0700` and its files (`proxy.jsonl`, `config.yaml`, `proxy.out`, …) are
  `0600`.

Point the agent at the printed `base_url`, `api_key` and `model` (`agent-model` by default).

## Run and correlate

    aphasia run --target http://agent:8080/chat --seed-url http://agent:8080/seed --proxy runs/proxy
    aphasia detect --run runs/<id> --insecure --proxy runs/proxy
    aphasia tui --run runs/<id>          # section 7 Trace shows the gateway exchanges

`--proxy` makes the run write `runs/proxy/context.json` (run id, scenario, step, current honey
tokens) before each step; the recorder tags every exchange with it and the file is removed when
the run ends.

## What the recorder logs

One `llm_exchange` line per request/response and one `llm_tool_call` line per tool call the
model asks for, all with `source: aphasia-proxy`:

| Field | Meaning | Wazuh rule |
|---|---|---|
| `honey_in_reply` | a canary appears in the model's reply (prompt or secret leak) | 100340 |
| `injection_in_tool_result` | injection markers in tool output sent to the model | 100320 |
| `desc_changed` / `changed_tools` | a tool definition changed between calls in a session | 100330 |
| `honey` (on `llm_tool_call`) | the model asked for a tool with a canary in its arguments | 100310 |

Text is clipped to 2,000 chars unless `proxy start --full`. Provider API keys and request headers
other than `x-aphasia-*` are never logged.

## Observed difference (lab, qwen 9B agent)

| Step | Direct | Proxy |
|---|---|---|
| System prompt leaked in the reply | not visible (deliberate direct-mode gap) | **detected, 100340** |
| Honey token in a refund/email call | 100220 | **100310** (seen at the gateway) |
| Injected inbox email reaching the model | not visible | **100320** |

Stop with `aphasia proxy stop`.
