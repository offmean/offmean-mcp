# Offmean MCP Client & Skill Kit (`offmean/offmean-mcp`)

Remote Streamable HTTP MCP server breaking the **Artificial Hivemind** via isolated 10-domain bisociation (60-domain causal bank), 2-lab zero-temperature Slop-Meter scoring, C-K Theory expansion, and web-grounded prior-art market stress tests.

* **Live Remote Endpoint:** `https://mcp.offmean.com/mcp`
* **Discovery Server Card:** `https://offmean.com/.well-known/mcp/server-card.json`
* **Full API Reference:** https://offmean.com/docs/mcp
* **Free Standalone Slop-Meter:** https://offmean.com/slop-meter
* **Empirical Study (5,654 AI ideas audited):** https://offmean.com/study/4110-ai-ideas-hivemind

## Quick Setup (Claude Desktop, Claude Code, Cursor, Windsurf)

1. Sign in at https://offmean.com/app (new verified accounts receive **10 free starter credits**, zero card required).
2. Open the **MCP Keys** tab and mint a scoped Bearer key (`off_live_...`) with a hard daily credit cap.
3. Add this block to your MCP client configuration:

```json
{
  "mcpServers": {
    "offmean": {
      "url": "https://mcp.offmean.com/mcp",
      "headers": {
        "Authorization": "Bearer off_live_your_key"
      }
    }
  }
}
```

## Available Tools (8)

| Tool | Credits | Mode | Purpose |
|---|---:|---|---|
| `check_banality` | 0 (capped) | Sync | Surface 5 AI Hivemind clichés + 1 distant-domain collision |
| `score_banality` | 3/day free, then 2 cr. | Sync | 2-lab temp=0 Slop-Meter score (0..100) + shareable URL |
| `ck_expand_idea` | 2 cr. | Sync | Expand 1 seed idea into 3 C-K variants + K-locks + 7-day tests |
| `quick_collide` | 3 cr. | Sync | Ban clichés + collide across 3 isolated distant domains |
| `stress_test_idea` | 5 cr. | Sync | Live web prior-art & graveyard check (`Kill`/`Test`/`Build`) |
| `start_ecart` | 10 cr. (`light`) / 30 cr. (`full`) | Async | Full 10-domain isolated C-K cycle (+ top-3 market stress-tests in `full`) |
| `get_ecart_status` | 0 cr. | Sync | Poll workflow stage & progress |
| `get_ecart_result` | 0 cr. | Sync | Fetch full C-K JSON tree, K-locks, grounded prior art & canvas URL |

## Smoke Test (No Key Required for Discovery)

```bash
curl -s -X POST https://mcp.offmean.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Agent Skill Installation

Copy `SKILL.md` into your project's `.claude/skills/offmean-ideation/`, `.cursor/skills/offmean-ideation/`, or `.agents/skills/offmean-ideation/` directory so your coding agent automatically checks for AI clichés and prior art before scaffolding new products or features.
