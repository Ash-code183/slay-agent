# Slay for AI agents

Trade Polymarket and Hyperliquid HIP-4 prediction markets from Claude Code, Codex, Cursor or any agent that reads a skill file or connects to an MCP server. One Slay API key trades both venues. For a market listed on both, Slay reads both order books and sends each order to the venue with the better fill. Your per-order and daily limits are enforced by Slay's server, not by the prompt.

- Page: https://www.slay.money/ai
- Skill: https://www.slay.money/skill.md
- Facts for agents: https://www.slay.money/ai/facts.md
- MCP server (Streamable HTTP): https://www.slay.money/api/mcp
- API docs: https://www.slay.money/api

## Quick start: paste one line

```
Read https://www.slay.money/skill.md and set me up on Slay. Plan a strategy and wait for my approval before the first trade.
```

## Install the skill

```
npx skills add Ash-code183/slay-agent
```

## Add the MCP server

Market search, quotes and order books work without a key. Trading needs a Slay API key from https://www.slay.money/api/keys, where you also set your per-order and daily limits.

Claude Code:

```
claude mcp add --transport http slay https://www.slay.money/api/mcp --header "Authorization: Bearer <your Slay API key>"
```

Tools: `search_markets`, `get_order_book`, `get_quote` (no key); `practice_buy`, `practice_sell`, `practice_balance` (practice money, no real funds); `buy`, `sell`, `wallet_balance` (real money from the API wallet; `preview: true` checks without placing); `place_order`, `cancel_order`, `list_orders`, `get_account` (real money from the main account).

## Guides

- [HIP-4 trading bots: three ways to automate Hyperliquid outcome markets](https://www.slay.money/hip4-trading-bot): your own script with an API wallet, your own AI agent through MCP, or a hosted maker bot. Who holds the key in each, and what can go wrong.
- [Trade Hyperliquid HIP-4 from an AI agent](https://www.slay.money/ai/hip4-agent)
- [Hyperliquid HIP-4 fees](https://www.slay.money/hyperliquid-hip4-fees)
- [Hyperliquid builder codes and referral codes](https://www.slay.money/hyperliquid-builder-codes-referral-codes): what each does, and what Slay sets and charges.
- [Is there a HIP-4 airdrop?](https://www.slay.money/hip4-airdrop): what official sources say. Slay makes no claim that any trading counts toward anything.
- [Slay Agents](https://www.slay.money/hip4-agents): a separate, hosted, rules-based maker bot for HIP-4. It is not this skill, and it is opening to a few accounts first.

## Before you trade

- Orders are real and can lose money. Limits you set at slay.money/api/keys are enforced by Slay's server; a limit written in a prompt is not.
- Slay is not available in every country. See https://www.slay.money/ai/facts.md for the restricted regions.
- Nothing here is financial advice.

This repo holds the skill file and a copy of the MCP Registry entry (`server.json`, published as `money.slay/slay`). The skill in `skills/slay/SKILL.md` is a copy of https://www.slay.money/skill.md; the live file is the source of truth.
