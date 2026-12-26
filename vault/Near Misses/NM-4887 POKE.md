---
near_miss: "NM-4887"
symbol: "POKE"
contract: "0x33CF6f900f3904B8d3077Fa44B6c5d4bA457afE6"
detected_at: "2026-12-25T22:23:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/51=1.37 (need >=2)"
margin_diff: -0.627
margin_diff_pct: -31.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.378
max_drawdown_pct: -4.94
chg_30m_pct: -4.94
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -6.823
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4887 POKE

Coin: [[POKE-33cfafe6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/51=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $41,743 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/51=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.378%, max drawdown -4.94%, 30m change -4.94%, first touch neither, hypothetical exit BREAKEVEN -6.823% → LOSS
