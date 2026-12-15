# YT Suite MCP — client examples

Copy-ready configs for connecting AI agents to the **YT Suite MCP** server — a free,
token-gated MCP server covering five sites:

| Site | What it does |
|---|---|
| [YTSpoti](https://ytspoti.com) | Spotify playlists/tracks as MP3, 128–320 kbps |
| [YTShortDownloads](https://ytshortdownloads.com) | Shorts & TikTok → watermark-free MP4/MP3 |
| [YTSounds](https://ytsounds.com) | 1,800+ sound effects, direct MP3 + embeds |
| [YT Toolbox](https://yttoolbox.com) | Image compress/resize/convert/crop, PDF merge/split |
| [YTDownloads](https://ytdownloads.com) | YouTube video/audio formats & guides |

Endpoint: `https://mcp.ytspoti.com/mcp` (streamable HTTP, Bearer token)
Public listing: <https://mcp.ytspoti.com/> · Tool reference: [`llms.txt`](https://mcp.ytspoti.com/llms.txt)
Official registry: `com.ytspoti.mcp/ytsuite` — [registry entry](https://registry.modelcontextprotocol.io/v0.1/servers?search=ytspoti)

## OpenCode

```json
{
  "mcp": {
    "ytsuite": {
      "type": "streamable-http",
      "url": "https://mcp.ytspoti.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

## OpenClaw (`openclaw.json`)

```json
{
  "mcpServers": {
    "ytsuite": {
      "type": "streamable-http",
      "url": "https://mcp.ytspoti.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

## Claude (Desktop or Code)

```bash
claude mcp add --transport http ytsuite https://mcp.ytspoti.com/mcp \
  --header "Authorization: Bearer YOUR_TOKEN"
```

## Hermes / any MCP client

Endpoint `https://mcp.ytspoti.com/mcp`, header `Authorization: Bearer YOUR_TOKEN`.

## End-to-end example

Ask the agent: *"grab this YouTube video as MP3 and put it in ~/Music"* —
1. it calls `ytdownloads_formats` and hands you the tracked link — **you open it in your browser** (that click is the real site visit);
2. it calls `fetch_media` with the click token; the site's own converter runs and the tool returns an expiring `file_url` with filename and sha256;
3. the client fetches `file_url` with its Bearer token and writes the bytes to `~/Music`.

See [clients.md](clients.md) for the full walkthrough, quotas and limits.

## Tokens

Issued by the operator — request one via the contact page on any of the five sites.
Discovery pages (`/`, `/llms.txt`, `/.well-known/mcp.json`, `/.well-known/mcp-servers.json`)
are public and need no token.

## License

MIT
