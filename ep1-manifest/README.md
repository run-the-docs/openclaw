# Episode 1: Smart LLM Routing with Manifest

> **Watch:** [Run the Docs — OpenClaw Ep 1](https://youtube.com/@run-the-docs) *(coming soon)*

## What you'll learn

- Why routing all queries to the same model wastes money
- How Manifest scores queries in <2ms and picks the right model
- Automatic fallbacks when a model fails
- Install in 3 commands (cloud or local mode)

## Install (cloud)

```bash
openclaw plugins install manifest
openclaw config set plugins.entries.manifest.config.apiKey "mnfst_YOUR_KEY"
openclaw gateway restart
```

Sign up for an API key at [app.manifest.build](https://app.manifest.build).

## Install (local — no data leaves your machine)

```bash
openclaw plugins install manifest
openclaw config set plugins.entries.manifest.config.mode local
openclaw gateway restart
```

Dashboard opens at **http://127.0.0.1:2099**

## Key concepts

| Concept | Detail |
|---------|--------|
| 23-dimension scoring | Manifest evaluates complexity, context length, task type in <2ms |
| Auto fallback | If GPT-4o fails → retry Claude instantly |
| Local mode | All telemetry stays on your machine |
| Cost reduction | Up to 70% vs routing everything to the big model |

## Next episode

Episode 2 covers ACP Agents — running Codex and Claude Code directly inside your Discord or iMessage conversations.
