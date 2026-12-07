# TEAMWARS Esports MCP — Valorant & CS2 data for AI assistants

A remote [Model Context Protocol](https://modelcontextprotocol.io) server that brings TEAMWARS esports data into your AI assistant: players, teams, tournaments, matches, rankings and organizers.

- **Server URL:** `https://teamwars.pro/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 (sign in with your TEAMWARS account and click Allow)
- **Works with:** Claude, ChatGPT, Claude Code, Codex, Gemini CLI, Cursor and other MCP clients
- **Docs:** https://teamwars.pro/mcp
- **Registry:** `pro.teamwars/esports` on the official MCP Registry

This repository holds setup guides and client config examples. The server itself is hosted by TEAMWARS; there is nothing to install or run.

## What you can ask

- "Summarise my last match."
- "Compare me with my teammate."
- "Find an Immortal duelist without a team."
- "How is my team's recent form?"
- "Where am I in the rankings?"
- "Which tournaments are open right now?"
- "Can I trust this organizer?"

Answers come from TEAMWARS data at the moment you ask.

## Requirements

- A TEAMWARS account ([sign up](https://teamwars.pro))
- A verified phone number on that account
- A linked game account

## Setup

### Claude (web, desktop, mobile)

1. Open **Settings → Connectors** and click **Add custom connector**.
2. Name: `TEAMWARS`, URL: `https://teamwars.pro/mcp`, then **Connect**.
3. Sign in to TEAMWARS and click **Allow**. Ask in a new chat.

On Team and Enterprise plans an organisation owner adds the connector first.

### ChatGPT

Add a custom connector in ChatGPT's connector settings with the URL `https://teamwars.pro/mcp`, then sign in to TEAMWARS and allow access.

### Claude Code

```bash
claude mcp add --transport http teamwars https://teamwars.pro/mcp
```

Then run `/mcp` inside Claude Code to sign in.

### Cursor / generic MCP clients

```json
{
  "mcpServers": {
    "teamwars": {
      "url": "https://teamwars.pro/mcp"
    }
  }
}
```

### Gemini CLI (`~/.gemini/settings.json`)

```json
{
  "mcpServers": {
    "teamwars": {
      "httpUrl": "https://teamwars.pro/mcp"
    }
  }
}
```

### Codex (`~/.codex/config.toml`)

```toml
[mcp_servers.teamwars]
url = "https://teamwars.pro/mcp"
```

## Privacy

The server only shares data that is already public on TEAMWARS: profiles and ranks, match statistics, teams and tournaments, rankings and organizer scores. You can remove the connection at any time from your assistant's connector settings.

## Related

- [Free Esports News API](https://github.com/teamwarspro/esports-news-api): Valorant & CS2 tournament news in 28 languages (JSON + RSS)
- [Esports tournaments on TEAMWARS](https://teamwars.pro/tournaments)

## License

The config examples in this repository are MIT licensed. Access to the TEAMWARS MCP server and its data is provided under the terms on https://teamwars.pro.

---

TEAMWARS isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and all associated properties are trademarks or registered trademarks of Riot Games, Inc. TEAMWARS is not affiliated with Valve; Counter-Strike 2 is a trademark of Valve Corporation.
