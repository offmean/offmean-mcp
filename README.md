# Offmean MCP Client & Skill Kit (`offmean/offmean-mcp`)

Remote Streamable HTTP MCP server helping founders, product builders, and autonomous AI agents escape generic AI ideas, generate differentiated product angles, and verify live market prior art before writing code.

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

## Available Tools (v2.0, 8 Tools)

| Tool | Credits | Mode | Purpose |
|---|---:|---|---|
| `check_obvious_answers` | 0 (capped) | Sync | Surface the 5 default AI clichés for your problem + 1 original product angle |
| `score_originality` | 3/day free, then 2 cr. | Sync | Objective 0 to 100 Slop-Meter score vs default AI answers + shareable URL |
| `expand_angles` | 2 cr. | Sync | Turn 1 seed idea into 3 sharpened product variants + key risks + 7-day tests |
| `generate_angles` | 3 cr. | Sync | Exclude obvious clichés and return 3 distinct product concepts + 7-day tests |
| `stress_test_idea` | 5 cr. | Sync | Live web competitor & dead-startup check (`Kill` / `Test` / `Build`) with verified URLs |
| `start_discovery` | 10 cr. (`light`) / 30 cr. (`full`) | Async | Complete discovery session with deduplicated angles, key risks & 1-page brief (+ top-3 market stress-tests in `full`) |
| `get_discovery_status` | 0 cr. | Sync | Poll discovery session stage & progress |
| `get_discovery_result` | 0 cr. | Sync | Fetch complete concepts, key risks, grounded prior art & workspace URL |

## Safety Guardrails for Autonomous Agents

* **Per-key daily credit caps:** enforce a hard daily limit on every Bearer key so looping agents never drain your wallet.
* **60-second idempotency:** identical retries within 60 seconds return the cached output with zero double billing.
* **Automatic refunds:** failed upstream calls automatically refund reserved credits.
* **Prompt-injection isolation:** external web search evidence inside `stress_test_idea` and `get_discovery_result` is isolated inside `untrusted_web_findings`.

## Smoke Test (No Key Required for Discovery)

```bash
curl -s -X POST https://mcp.offmean.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Agent Skill Installation

Copy `SKILL.md` into your project's `.claude/skills/offmean-ideation/`, `.cursor/skills/offmean-ideation/`, or `.agents/skills/offmean-ideation/` directory so your coding agent automatically checks for AI clichés and market prior art before scaffolding new products or features.
