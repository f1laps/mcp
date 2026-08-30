# F1Laps MCP examples

The endpoint is the same in every compatible client:

```text
https://www.f1laps.com/mcp
```

## A first conversation

1. Add the F1Laps MCP as a custom connector and approve read-only access.
2. Ask the assistant to check what F1Laps data your account can use.
3. Start with a specific question about one lap, track, or period.

For example:

> Find my latest valid Monaco lap and compare it with my personal best.

The assistant can find the relevant account laps, report the time and sector differences, and use
detailed driving data when your plan and those laps include accessible telemetry.

To use a public pace reference, ask:

> Compare my fastest Silverstone lap with the fastest public leaderboard lap.

The comparison should separate measured differences from possible causes. Assists, controller,
conditions, car performance, and setup can prevent a leaderboard lap from being a like-for-like
target.

For a broader review, ask:

> Show my best time at each track and where I improved this month.

Or combine personal and community data:

> Compare the setup from my fastest lap with the community range for this track.

## Client setup

### ChatGPT and Claude

Use the current [F1Laps MCP connection guide](https://www.f1laps.com/faqs/f1laps-mcp/). Menu names
and connector availability can depend on the client plan and workspace settings.

### Clients that read an `mcpServers` file

`mcp-config.json` contains a common configuration shape:

```json
{
  "mcpServers": {
    "f1laps": {
      "type": "http",
      "url": "https://www.f1laps.com/mcp"
    }
  }
}
```

Check the client's documentation for its file location and exact field names.

## Notes

- Use the exact address without a trailing slash.
- Sign in through the branded F1Laps approval screen.
- No separate API key or client secret is needed.
- The connection is read-only.
