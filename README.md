# bob-tools

Claude plugins for the Bank of Bots team.

## bob-linear

Ask Claude "make a Linear ticket for this" and paste a Slack thread, email or #customer-chats summary. It writes a complete Linear issue and attaches the customer from Attio.

Install in Claude Code (any account):

```
/plugin marketplace add <owner>/bob-tools
/plugin install bob-linear@bob-tools
```

Then connect Linear and Attio in that account. Without them it can't create issues or find customers.
