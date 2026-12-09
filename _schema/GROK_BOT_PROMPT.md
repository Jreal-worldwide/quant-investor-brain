# xAI Grok Bot -> Quant 2.0 Sentiment Connector

Paste the prompt below into your **xAI Grok Bot** scheduled task (e.g., every 4–6 hours).
Quant 2.0 supports **BOTH** automatic drop-folder sync (Option A — zero open ports!) AND direct webhook POST (Option B).

---

## Option A — Drop JSON into GitHub-Synced `06-Sentiment-Logs/` (Recommended, Zero Open Ports)
Give your Grok Bot push access to your Investor Brain GitHub repo and paste this prompt:

```text
Every 4 hours, scan live X/Twitter sentiment for BTC, ETH, SOL, HYPE, ZEC, GOLD, and SP500.
Focus on mid-term (1-6 month) narrative shifts, KOL/whale positioning tone, euphoria vs panic extremes, and major catalysts.

Write a JSON file to `06-Sentiment-Logs/YYYY-MM-DD_HHMM_grok.json` with this exact schema:
{
  "readings": [
    {
      "source": "grok_bot",
      "asset": "BTC",
      "horizon": "mid",
      "score": 42,
      "summary": "2-sentence read of current X crowd mood and why it shifted.",
      "key_narratives": ["ETF inflows accelerating", "Retail still skeptical"],
      "tags": ["narrative/etf-flows", "crowd/disbelief"]
    }
  ]
}
Scoring scale: -100 (extreme capitulation/panic) to +100 (extreme euphoria/mania), 0 = neutral.
Commit and push cleanly to the repo.
```

## Option B — Direct HTTP Webhook (`POST /api/sentiment/ingest`)
If you expose `http://127.0.0.1:8765` via Cloudflare Tunnel / Tailscale Funnel and set `SENTIMENT_INGEST_TOKEN` in `.env`, have Grok Bot POST each asset object directly:

```bash
curl -X POST "https://<your-tunnel-url>/api/sentiment/ingest" \
  -H "Authorization: Bearer $SENTIMENT_INGEST_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "source": "grok_bot",
    "asset": "BTC",
    "horizon": "mid",
    "score": 42,
    "summary": "Smart money accumulating while retail remains skeptical.",
    "key_narratives": ["ETF inflows", "Spot bid returning"],
    "tags": ["narrative/etf-flows"]
  }'
```

Quant 2.0 automatically computes **24h Sentiment Velocity**, detects **Price/Sentiment Divergence** (`EUPHORIA_TOP_RISK` / `CAPITULATION_BOTTOM_OPPORTUNITY`), archives a linked Obsidian note, and **auto-grades Grok's 1w & 1m hit rate**.
