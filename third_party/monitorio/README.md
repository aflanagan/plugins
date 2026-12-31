# Monitor.io

Connect agents to [Monitor.io](https://monitor.io) through its official hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

Monitor.io monitors cron jobs, background workers, heartbeats, websites, APIs, and application errors, and alerts you when they fail.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **Monitor.io**.
3. Click **Install**, then sign in to Monitor.io through your browser.

Or run `/add-plugin monitorio` in chat.

## MCP

```json
{
  "mcpServers": {
    "monitorio": {
      "type": "http",
      "url": "https://monitor.io/mcp"
    }
  }
}
```

Sign in with OAuth. The plugin stores no API keys. Headless clients can use an SDK Integration API key as a bearer token; see the [MCP documentation](https://monitor.io/docs/mcp-server).

## What agents can do

- Check the health of monitors and investigate failures.
- Create, pause, and update cron job, heartbeat, and uptime monitors.
- Investigate issues and application errors, and query metrics.
- Manage alerts and status pages.
- Read the [agent quick start](https://monitor.io/docs/agents) before setting up or changing monitoring.

## Links

- [MCP server documentation](https://monitor.io/docs/mcp-server)
- [Privacy policy](https://monitor.io/privacy)
- [Terms](https://monitor.io/terms)
- [Support](https://monitor.io/help): support@monitor.io

## License

MIT
