# Wälo

Wälo is the user's personal finance app. The `walo` MCP server gives you their own data and tools:
balances per account, transactions, spending by category or merchant, budgets, debts and credit cards,
investments, goals, cash-flow forecast and financial health.

- Read before you answer: never ask the user for a figure Wälo already has (balances, debts, budget).
- Recording is a separate permission the user grants at sign-in. Many write tools work in two steps:
  without `confirm: true` they only propose; show the proposal and wait for the user's yes.
- Wälo never moves money: recording a payment or a transfer only writes it down in Wälo.
- If you are unsure which tool to use, call `get_help`.

Sign-in: the first call opens Wälo's OAuth page in the browser (no token to paste).
