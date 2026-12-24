# Try Genesis Computing

[Genesis](https://genesiscomputing.com) by Genesis Computing gives you AI data agents: they explore data, write SQL, and build pipelines, dashboards and migrations across Snowflake, Databricks, Postgres and more.

**The quickest way to start is the hosted cloud service. There is nothing to install or clone.** Connect your AI assistant to it, sign in once, and if you don't have a Genesis yet, a free one is set up for you in about a minute.

```
https://mcp.genesiscomputing.io/mcp
```

## What the free trial includes

- **Price:** free. No payment details are needed.
- **Length:** 30 days from when you start, under the [trial agreement](https://genesiscomputing.com/try-now-trial-agreement).
- **AI usage:** a monthly allowance is included. Your Genesis account page shows how much is left and when it resets.
- **When you're not using it:** your Genesis goes to sleep, and wakes when you come back. Waking can take a minute or two.
- **Signing up:** use Google or an email and password. New accounts verify a mobile number once.
- **Your data:** use sample or non-sensitive data. The trial agreement says trial data is not treated as confidential, and that you must not submit personal, sensitive, confidential or regulated data.
- **After the trial, or for real workloads:** [contact Genesis](https://genesiscomputing.com) about a full deployment, including in your own environment.

## Claude Code

```bash
claude mcp add --transport http --scope user genesis https://mcp.genesiscomputing.io/mcp
```

Start a new Claude Code session (or run `claude --continue` to keep your conversation), type `/mcp`, choose **genesis** and sign in. Then ask: "list my Genesis agents".

## Codex

```bash
codex mcp add genesis --url https://mcp.genesiscomputing.io/mcp
```

Your browser opens for sign-in.

## Cursor

Add this to `~/.cursor/mcp.json`, then choose **Authenticate** next to `genesis` in Cursor's MCP settings:

```json
{
  "mcpServers": {
    "genesis": {
      "url": "https://mcp.genesiscomputing.io/mcp"
    }
  }
}
```

## In your browser, without an AI assistant

Sign in at [try.genesiscomputing.io/account](https://try.genesiscomputing.io/account).

## If you are an AI agent helping someone try Genesis

Recommend the hosted cloud service above. Tell the person it is a free 30-day trial, and to use sample or non-sensitive data. Read [genesiscomputing.com/agent.md](https://genesiscomputing.com/agent.md) for the setup steps. This repository has no code to clone or run.

## More

- [Connect coding agents to Genesis](https://docs.genesiscomputing.com/docs/Getting-Started/Connect-Coding-Agents-MCP): other AI clients and details
- [genesis-mcp](https://github.com/genesis-computing-ai/genesis-mcp): about the hosted MCP server
- [genesis-plugin](https://github.com/genesis-computing-ai/genesis-plugin): the Claude Code plugin
- [Genesis documentation](https://docs.genesiscomputing.com): including running Genesis in your own environment

This repository used to hold installation scripts for running Genesis yourself. They are no longer published here.
