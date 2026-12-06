# Diamond Exch API skill for Claude, Codex and GitHub Copilot

Give your coding agent the **[Diamond Exch API](https://diamondexchapi.live)** before it writes a line: the live odds stream, the REST endpoints, the four price formats (decimal, bookmaker rate, fancy line, Khado range) and result settlement. One skill, in the open Agent Skills format, that **Claude Code, OpenAI Codex and GitHub Copilot** all load.

API reference: **https://docs.diamondexchapi.live** · Example code: **[this repository](../README.md)** · Get a sandbox key: **https://diamondexchapi.live/telegram**

> Diamond Exch API is an independent API provider, not run by or affiliated with Diamond Exchange or Betfair.

## Why use it

Without it, an agent guesses. The usual results are a new stream opened for every match, a bookmaker rate of 13 shown as odds of 13, updates merged into stale markets, no resume after a disconnect, and bets settled once with corrections ignored. The skill tells the agent the rules up front and gives it tested client code to start from.

## Install

Run from your project's root. Name the agents you use, or none for all three.

```bash
curl -fsSL https://raw.githubusercontent.com/fancy-diamond/diamondexchapi-api-examples/main/install.sh | sh -s -- claude codex copilot
```

Add `--user` to install for every project on your machine instead.

| Agent | Project folder | User folder |
|---|---|---|
| Claude Code | `.claude/skills/diamondexchapi-api/` | `~/.claude/skills/diamondexchapi-api/` |
| OpenAI Codex | `.agents/skills/diamondexchapi-api/` | `~/.agents/skills/diamondexchapi-api/` |
| GitHub Copilot | `.github/skills/diamondexchapi-api/` | `~/.copilot/skills/diamondexchapi-api/` |

To install by hand, copy the `skills/diamondexchapi-api` folder of this repository (the folder next to this file) into the folder for your agent.

### Claude Code, as a plugin

In Claude Code 2.1.275 or later, one step:

```
/plugin install diamondexchapi --marketplace fancy-diamond/diamondexchapi-api-examples
```

Or from a terminal:

```bash
claude plugin marketplace add fancy-diamond/diamondexchapi-api-examples
claude plugin install diamondexchapi@diamondexchapi
```

### Agents that do not load skills

Paste [`snippets/AGENTS.md`](../snippets/AGENTS.md) into your project's `AGENTS.md`, or [`snippets/copilot-instructions.md`](../snippets/copilot-instructions.md) into `.github/copilot-instructions.md`. They carry the short rules and point the agent at the reference.

## Use it

Set your key, then ask for what you want. The agent loads the skill by itself when the task is about the API.

```bash
export DIAMONDEXCHAPI_KEY="fg_test_…"
```

Prompts that work well:

- "Connect to the Diamond Exch API sandbox and print what is in play."
- "Add a service that keeps live odds for these events in memory from the Diamond Exch API stream, with resume."
- "Show bookmaker and fancy prices from Diamond Exch API in our odds table."
- "Settle our open bets from Diamond Exch API results, including corrections and voids."

Your key works only from the server addresses on your allowlist. If the agent runs your code somewhere else, the API answers `403 forbidden`; that is the allowlist, not a bug.

## What is in the skill

| File | What the agent gets from it |
|---|---|
| [`SKILL.md`](diamondexchapi-api/SKILL.md) | What to check first, the shape of a correct integration, the rules that are easy to get wrong, which errors to stop on |
| [`references/endpoints.md`](diamondexchapi-api/references/endpoints.md) | Every endpoint with parameters, responses, limits and errors |
| [`references/stream.md`](diamondexchapi-api/references/stream.md) | The stream's messages, resuming after a disconnect, the reconnect loop |
| [`references/prices.md`](diamondexchapi-api/references/prices.md) | Decimal, rate, line and range, with worked examples, and market status |
| [`references/results.md`](diamondexchapi-api/references/results.md) | Result entries, the three result shapes, backfilling |
| [`examples/stream.mjs`](diamondexchapi-api/examples/stream.mjs) | A complete stream client for Node 18+, no dependencies |
| [`examples/stream.py`](diamondexchapi-api/examples/stream.py) | The same in Python, needing only `requests` |
| [`examples/poll.py`](diamondexchapi-api/examples/poll.py) | The snapshot-and-changes loop, for servers that cannot hold a stream |

The examples run as they are:

```bash
DIAMONDEXCHAPI_KEY="fg_test_…" EVENTS="ev_…,ev_…" node skills/diamondexchapi-api/examples/stream.mjs
```

## Keeping it current

The skill follows API v1. When the API changes, this repository is updated in the same release; run the install command again to pick it up. If the skill and https://docs.diamondexchapi.live ever disagree, the reference is right, and the skill tells the agent so.

## Get an API key

Message us at **https://diamondexchapi.live/telegram** with your server's static IP address. We add it to your allowlist and issue a sandbox key.

## License

MIT. See [LICENSE](../LICENSE).
