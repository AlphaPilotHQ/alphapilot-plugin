# AlphaPilot plugin

Test factors, backtest strategies on crypto and US stock data, and manage your [AlphaPilot](https://www.alphapilot.tech) strategies from Claude Code, Codex or Antigravity.

The easiest way to install: open [Agent setup](https://www.alphapilot.tech/agent-setup), copy the setup prompt and paste it into your agent.

## Install it yourself

Claude Code:

```text
/plugin marketplace add AlphaPilotHQ/alphapilot-plugin
/plugin install alphapilot@alphapilot
```

Codex:

```bash
codex plugin marketplace add AlphaPilotHQ/alphapilot-plugin
codex plugin add alphapilot@alphapilot
```

Antigravity:

```bash
git clone https://github.com/AlphaPilotHQ/alphapilot-plugin
agy plugin install ./alphapilot-plugin/plugins/alphapilot
```

Other agents: add `https://api.alphapilot.tech/mcp` as a remote HTTP MCP server.

Then sign in: your browser opens an AlphaPilot page, and you click Allow. There is no API key. Starting a live run, deposits and withdrawals stay on alphapilot.tech, where you confirm them yourself.

[Privacy](https://www.alphapilot.tech/privacy) · [Terms](https://www.alphapilot.tech/terms)
