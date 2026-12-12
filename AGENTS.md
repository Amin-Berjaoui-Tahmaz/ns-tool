# ns-tool: context for coding agents

Mijn NS work-trip selector (Playwright). Two modes: `ns_tool.auto` (unattended, monthly statement PDF to Telegram) and `ns_tool.cli` (interactive; Amin clicks Download himself). README has the details.

## Constraints
- **Used by personal-server** (`mcp/ns`), pip-installed at a pinned commit (`NS_TOOL_REF` in `mcp/ns/Dockerfile`). It imports `month_bounds`, `notify`, `period_option` from `ns_tool.auto` and runs `python -m ns_tool.auto --month YYYY-MM --config PATH`, then picks the newest PDF from `./downloads/` (relative to the working directory). Keep those names, flags and the PDF location stable, or change both repos together. After a change: push here, then bump `NS_TOOL_REF` there.
- `auto` exits 0 only on success and reports to Telegram itself, both on success (just the PDF) and on failure ("FAILED" + screenshot + HTML). Keep it that way: the server relies on it.
- `--month` only works for this month or last month (NS's period dropdown has only those).
- **Public repo:** made-up stations and trips in docs and tests, never real ones. `config.yaml` and `.env` are gitignored; never commit or read them.
- Never run `auto` against the real NS account or send to the real bot: that's Amin's call. Tests run without a browser or network.
- Python >= 3.10; `ns_tool` is mypy strict.

## Checks
```bash
uv run pytest
```
```bash
uv run mypy ns_tool
```
