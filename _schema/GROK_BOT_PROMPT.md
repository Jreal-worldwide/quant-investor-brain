# xAI Grok Bot -> Quant 2.0 Multi-Horizon Sentiment Connector (v2)

Paste this updated prompt into your **xAI Grok Bot** scheduled task (every 4 hours).
It outputs **3 matched horizons per asset** (`short` = 24h tactical, `mid` = 1–6M priority, `long` = 6–18M cycle) into `https://github.com/Jreal-worldwide/quant-investor-brain.git` (`main`).

---

```text
Every 4 hours, scan live X/Twitter sentiment for BTC, ETH, SOL, HYPE, ZEC, GOLD, and SP500 across THREE separate horizons for each asset:
1. "short" (24h tactical mood: intraday reactions, breaking news, short-term fear/greed spikes)
2. "mid" (1–6 month priority mood: swing narratives, ETF/liquidity flows, positioning debates, capitulation vs euphoria)
3. "long" (6–18 month macro/cycle mood: structural adoption, cycle top/bottom conviction, secular thesis)

Write ONE JSON file to `06-Sentiment-Logs/YYYY-MM-DD_HHMM_grok.json` containing 21 reading objects (7 assets × 3 horizons) using this exact schema:
{
  "readings": [
    {
      "source": "grok_bot",
      "asset": "BTC",
      "horizon": "short",
      "score": -30,
      "summary": "1-2 sentence read of 24h X mood and immediate catalyst.",
      "key_narratives": ["Post-Fed bounce", "CPI volatility watch"],
      "tags": ["horizon/24h", "narrative/cpi"]
    },
    {
      "source": "grok_bot",
      "asset": "BTC",
      "horizon": "mid",
      "score": -55,
      "summary": "1-2 sentence read of 1-6M mid-term X mood and positioning.",
      "key_narratives": ["Capitulation phase debate", "Exchange inflows"],
      "tags": ["horizon/mid", "crowd/fear"]
    },
    {
      "source": "grok_bot",
      "asset": "BTC",
      "horizon": "long",
      "score": 25,
      "summary": "1-2 sentence read of 6-18M structural cycle conviction on X.",
      "key_narratives": ["Sovereign & institutional adoption intact"],
      "tags": ["horizon/long", "narrative/cycle"]
    }
  ]
}

Scoring scale: -100 (extreme capitulation/panic) to +100 (extreme euphoria/mania), 0 = neutral.
Commit and push cleanly to `main` on https://github.com/Jreal-worldwide/quant-investor-brain.git.
```
