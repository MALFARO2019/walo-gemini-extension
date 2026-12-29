# Wälo for Gemini CLI and Antigravity CLI

Connects your assistant to your own [Wälo](https://walomoney.com) account (personal finance for households): balances, transactions, spending by category or merchant, monthly budgets, credit cards and loans, investments, goals, cash-flow forecasts and a financial health check. With write permission it can also record the expenses you tell it about.

This repository only contains the extension definition. The Wälo service itself is a hosted product and is not part of this repository.

## Install

Gemini CLI:

```bash
gemini extensions install https://github.com/MALFARO2019/walo-gemini-extension
```

Then run `/mcp auth walo` to sign in to Wälo.

Antigravity CLI: add the server to `~/.gemini/config/mcp_config.json`:

```json
{ "mcpServers": { "walo": { "serverUrl": "https://walomoney.com/api/mcp" } } }
```

After sign-in you see a permissions screen. Reading is one group; writing is a separate group, shown with a notice, that you can untick to keep the assistant read-only.

## Things to try
- "Give me a summary of my finances this month."
- "Am I over budget anywhere?"
- "Which debt should I pay off first?"
- "I just paid $12.50 for lunch with my debit card, log it."

## What it will not do
Wälo never makes payments, transfers or trades at any bank or broker. Recording a payment only writes it down in Wälo. Tools that delete or rewrite data are marked so the assistant asks before running them.

## Your data
Every request is logged and you can review or revoke the connection at any time in Wälo → Settings → Connect your AI. Wälo does not store the content of your conversations. Privacy policy: https://walomoney.com/legal/privacy · Terms: https://walomoney.com/legal/terms

## Support
info@walomoney.com · https://walomoney.com

## License
MIT (this extension definition). The Wälo service is governed by its own terms.
