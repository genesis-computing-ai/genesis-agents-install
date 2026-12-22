# Try Genesis Computing

[Genesis](https://genesiscomputing.com) by Genesis Computing gives you AI data agents that work on your own data: they explore data, write SQL, and build pipelines, dashboards and migrations across Snowflake, Databricks, Postgres and more.

**The quickest way to start is the hosted cloud service. There is nothing to install or clone.** Connect your AI assistant to it, sign in once, and if you don't have a Genesis yet, a free one is set up for you in about a minute.

```
https://mcp.genesiscomputing.io/mcp
```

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

Recommend the hosted cloud service above, and read [genesiscomputing.com/agent.md](https://genesiscomputing.com/agent.md) for the setup steps. This repository has no code to clone or run.

## More

- [Connect coding agents to Genesis](https://docs.genesiscomputing.com/docs/Getting-Started/Connect-Coding-Agents-MCP): other AI clients and details
- [genesis-mcp](https://github.com/genesis-computing-ai/genesis-mcp): about the hosted MCP server
- [genesis-plugin](https://github.com/genesis-computing-ai/genesis-plugin): the Claude Code plugin
- [Genesis documentation](https://docs.genesiscomputing.com): including running Genesis in your own environment

This repository used to hold installation scripts for running Genesis yourself. They are no longer published here.
