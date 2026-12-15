# ScrollSets Remote MCP Server

**Hosted US B2B contact intelligence, direct email/phone enrichment, live company web intelligence, and DNS MX/SPF/DMARC bounce grading over Remote MCP.**

- **Homepage & Free API Key (50 Free Credits, No Card):** https://sets.scrolltechlabs.com/
- **Remote MCP Endpoint:** `https://sets.scrolltechlabs.com/mcp`
- **Full Comparison & Architecture Breakdown:** https://viralgrowthmedia.io/scrollsets-clay-apollo-alternative-remote-mcp/
- **Privacy Policy:** https://sets.scrolltechlabs.com/privacy
- **Buyer Compliance Terms:** https://sets.scrolltechlabs.com/terms
- **Self-Serve Opt-Out Portal:** https://sets.scrolltechlabs.com/opt-out

## Why ScrollSets for AI Agents

Most B2B enrichment APIs burn credits even when they return empty fields, stale emails, or generic 1-800 switchboards. ScrollSets by Scroll Tech AI Labs LLC runs under the **Zero-Miss Billing Promise**: empty direct lookups deduct **0 credits**.

- **120,880+ live US B2B profiles** plus **500-row bulk CSV upload**
- **7 hosted Remote MCP tools** ready for Claude Desktop, Cursor, Windsurf, and custom Python agent fleets
- **Direct contact routing:** returns direct work/personal emails and direct phone numbers while skipping generic 1-800 switchboards
- **Live Bounce Shield:** real-time DNS MX, SPF, and DMARC catch-all verification before outbound sends
- **Transparent pricing:** Free 50-credit trial (no credit card), Starter `$79/mo` (2,500 credits), Growth `$199/mo` (10,000 credits), Scale `$499/mo` (35,000 credits)

## Hosted Remote MCP Tools

| Tool | Purpose |
| :--- | :--- |
| `scrollsets_search_people` | Search US B2B decision-makers by role, company, location, and seniority |
| `scrollsets_enrich_person` | Pull direct work/personal email and direct phone (0 credits on misses) |
| `scrollsets_scrape_company` | Extract live company intelligence, positioning, and key web signals |
| `scrollsets_grade_email` | Live DNS MX, SPF, and DMARC catch-all bounce risk grading |
| `scrollsets_usage` | Inspect remaining credit balance and recent usage |

*(Plus full web portal search and 500-row bulk CSV enrichment at https://sets.scrolltechlabs.com/)*

## Quick Setup (Claude Desktop / Cursor / MCP Clients)

1. Grab your free 50-credit Bearer API key (no credit card required) at https://sets.scrolltechlabs.com/.
2. Add the Remote MCP server config to your MCP client:

```json
{
  "mcpServers": {
    "scrollsets": {
      "url": "https://sets.scrolltechlabs.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SCROLLSETS_API_KEY"
      }
    }
  }
}
```

## Compliance & Data Rights

ScrollSets is designed for lawful US B2B research and outbound workflows. Buyers are responsible for TCPA, DNC, and CAN-SPAM compliance under our [Terms of Service](https://sets.scrolltechlabs.com/terms). Any individual can remove their record immediately via our live [Opt-Out Portal](https://sets.scrolltechlabs.com/opt-out).

## Related Scroll Tech Labs Resources

- **Scroll Tech Labs:** https://scrolltechlabs.com/
- **Bilingual US Tax & Compliance Deterministic RLVR Benchmark:** https://github.com/lauraego/bilingual-us-tax-rlvr-benchmark
- **Viral Growth Media:** https://viralgrowthmedia.io/
