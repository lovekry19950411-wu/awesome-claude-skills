---
name: groundmemo-prediction
description: Check a prediction market before acting — odds, recent move, liquidity/slippage, and position-size guardrails in one flow, free previews first.
---

# GroundMemo Prediction Pre-Trade Check

A four-step pre-trade check for Polymarket-style prediction markets:
**odds → move → liquidity → size**. Each step is a plain HTTPS GET against
the GroundMemo API (`https://groundmemo-muse.lovekry19950411.workers.dev`).
Free previews need no key, account, or wallet. Optional paid depth is
pay-per-call in USDC on Base via x402 (US$0.002–0.01 per step, US$0.019 for
the full flow); failed calls are not charged. This is a check, not
investment advice and not a bet recommendation.

## When to Use This Skill

- An agent or user is evaluating a prediction market and wants the current
  implied probability before deciding anything.
- A price looks interesting and you need to know whether it moved recently
  or is stale.
- You need to know whether an intended position size can actually get
  filled near the quoted price.
- You want a conservative position-size cap from a bankroll and a maximum
  loss percentage.

## What This Skill Does

1. **Odds** — markets matching a keyword with price / implied probability,
   liquidity, volume, end date, and resolution source.
2. **Move** — current price, 24h change in percentage points, direction,
   and spike level for one market.
3. **Liquidity** — best bid/ask, spread, and a fill verdict for an intended
   dollar size.
4. **Size** — conservative size cap, maximum loss, and a pass/block verdict
   from probability, price, bankroll, and max-loss percentage.

## How to Use

### Basic Usage

```
GET /api/prediction/check?q=bitcoin&limit=5
GET /api/prediction/move/check?slug=<market-slug>
GET /api/prediction/liquidity/check?slug=<market-slug>&amount_usd=100
GET /api/prediction/size/check?probability=0.6&price=0.5&bankroll_usd=1000&max_loss_pct=2
```

Run the steps in order and stop whenever the answer is already clear — the
free preview may be enough.

### Advanced Usage

Each step has a paid `/full` variant (append `/full` before the query
string) that returns deeper interpretation in one call instead of
assembling raw fields yourself: odds US$0.002, move US$0.002, liquidity
US$0.005, size US$0.01. An unpaid call returns HTTP 402 with x402 payment
requirements (USDC on Base); pay with any x402 client and keep your own
per-call and daily caps in that client.

## Example

**User**: "Is the Bitcoin dip market worth a closer look?"

**Output** (free odds check, trimmed):

```json
{
  "check": "prediction_markets",
  "query": "bitcoin",
  "tier": "free",
  "markets": [
    {
      "question": "Will Bitcoin dip to $40,000 by December 31, 2026?",
      "outcomes": [
        { "outcome": "Yes", "price": 0.0275, "implied_probability_pct": 2.75 },
        { "outcome": "No", "price": 0.9725, "implied_probability_pct": 97.25 }
      ],
      "volume_24h_usd": 222051.09,
      "end_date": "2027-01-01T05:00:00Z"
    }
  ]
}
```

Then check move and liquidity for that market's slug before considering
any size.

**Inspired by:** the GroundMemo pre-trade check flow (odds → move →
liquidity → size), built after external agents started paying per call for
the odds step and needed the follow-up checks in the same flow.

## Tips

- Treat market prices as implied probabilities before fees/spread; they
  move and can be wrong.
- A thin-liquidity verdict means the quoted price may not be fillable at
  your size — reduce size or skip, do not chase.
- Never place an order, move funds, or sign anything based solely on
  these checks; the decision and the keys stay with the owner.
- If a response says a data source is degraded, treat the output as
  unknown, not as a green light.

## Common Use Cases

- Screening prediction markets before a human reviews them.
- Guardrails inside an autonomous agent that reads market odds.
- Comparing quoted odds against fillable price and risk cap in one flow.

Machine-readable docs: `/openapi.json`, `/llms.txt`, and MCP at `/mcp` on
the base URL above. Source skill repo:
https://github.com/lovekry19950411-wu/groundmemo-prediction-skill
