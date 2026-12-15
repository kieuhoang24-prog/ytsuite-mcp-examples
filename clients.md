# End-to-end: "grab this track/video" with an agent

This walkthrough uses OpenCode, but any MCP client works the same way.

## 1. Configure the client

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

## 2. Ask

> "Grab Never Gonna Give You Up as a 320kbps MP3 and save it to ~/Music"

## 3. What the agent does

```
agent → ytspoti_lookup  { query: "spotify mp3" }
       ← { click_url: "https://mcp.ytspoti.com/c/<nonce>", ... }

YOU    → open click_url in a real browser
         (the click is recorded: real_visit=1, the site logs src=mcp)

agent → fetch_media { site: "ytspoti",
                      source: "https://open.spotify.com/track/4cOdK2wGLETKBW3PvgPWqT",
                      click_nonce: "<nonce>", quality: "320" }
       ← { ok: true, file_url: "https://mcp.ytspoti.com/f/<id>",
           filename: "Rick Astley - Never Gonna Give You Up.mp3",
           bytes: 8545004, sha256: "bf4eeb0c...", expires_in: 7200 }

agent → fetch file_url with its Bearer token
       → writes ~/Music/Rick Astley - Never Gonna Give You Up.mp3
```

## 4. Why the click is mandatory

The click is a real browser visit to the site — that is what funds the free
tools (ad impressions stay real, nothing is simulated). The server refuses:

| Attempt | Result |
|---|---|
| No click yet | `click_required` |
| Nonce reused | `nonce_consumed` |
| Nonce from a different site | `nonce_site_mismatch` |
| Click older than 30 min | `click_expired` |
| Bot user-agent click | never unlocks anything (`real_click=0`) |

## Limits

- 25 MB per file, per-token daily media quota (default 10), 500 tool calls/day
- Files served from `/f/<id>` expire after 2 hours
- Spotify links must be single tracks; YouTube/TikTok links via the shorts/downloads tools

## Verified

The full chain above was tested with a local model as the agent brain
(qwen4-35b on a LAN box) against the live server: tool selection, gated
retrieval on all five sites, and sha256 cross-checks all passed.
