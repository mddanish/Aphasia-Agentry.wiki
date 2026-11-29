# Development and Release

## Layout

    engine/     the aphasia Python package
      src/aphasia/cli.py, run.py, attacker.py, connectors/, canary/, evidence/, report/
      src/aphasia/config.py              instance config, the two LLMs, secrets
      src/aphasia/proxy/                 gateway control + recorder (proxy mode)
      src/aphasia/detect/                Wazuh correlation (aphasia detect)
      src/aphasia/tui/                   Textual TUI + setup wizard
      src/aphasia/data/                  scenarios, payloads, catalog, gap fixes
    fixture/    scripted vulnerable agent + MCP server; llm-agent/ real LLM agent
    deploy/     wazuh/ rules + lists + samples; proxy/ LiteLLM template; lab/ systemd unit
    scripts/    vm-setup.sh, check_9200.sh, wazuh_install_rules.sh
    docs/build/ SPEC, PLAN, WAZUH, WAZUH-INTEGRATION-TEST, LAB-MULTIHOST, TUI_STYLE

## Tests

    cd engine && uv run pytest -m "not live"      # offline engine suite (StubProvider; no network)
    # fixture suite (sandbox-inert + in-process seed end-to-end):
    uv run --with-editable ./engine --with flask --with "mcp>=2" --with pytest python -m pytest fixture/tests

A `@pytest.mark.live` test runs the real CLI against the fixture; it is skipped unless
`OLLAMA_HOST` is set and is excluded from CI.

## CI

`.github/workflows/ci.yml` runs the offline engine suite and the fixture suite (incl. the
sandbox-inert checks and the end-to-end seed run) on every push/PR. No Docker, no live tests.

## Build

    cd engine && uv build        # -> engine/dist/aphasia_agentry-<ver>-py3-none-any.whl + .tar.gz

The scenario/payload YAML ship inside the wheel (`aphasia/data/`), so an installed CLI works.

## Release & PyPI

`.github/workflows/publish.yml` runs on a published GitHub Release in two jobs:

1. **test** — the offline engine suite, the fixture suite, and a check that the tag (`vX.Y.Z`)
   equals `version` in `engine/pyproject.toml`. If any of these fail, nothing is published.
2. **release** (needs `test`, environment `pypi`) — `uv build`, attach the wheel + sdist to the
   release, publish to **PyPI via Trusted Publishing (OIDC)** — no stored token.

To cut a release:

1. Bump `version` in `engine/pyproject.toml` (a PyPI version can never be re-uploaded).
2. Merge to `main` with CI green; check `cd engine && uv build` locally if packaging changed.
3. Create a GitHub Release with tag `vX.Y.Z` on `main` (`gh release create vX.Y.Z --notes ...`).
4. Watch the `release` workflow; the wheel and sdist appear on the release and on PyPI.

(Trusted Publishing must be registered once on PyPI: Project → Publishing → GitHub, owner
`mddanish`, repo `Aphasia-Agentry`, workflow `publish.yml`, environment `pypi`.)
