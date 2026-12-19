---
near_miss: "NM-2195"
symbol: "WHOSRIGHT"
contract: "0x341165CBB1dACE628c6a9B17358DeD854417b94D"
detected_at: "2026-12-19T07:00:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/72=1.17 (need >=2)"
margin_diff: -0.833
margin_diff_pct: -41.65
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 14.641
max_drawdown_pct: -0.984
chg_30m_pct: null
tp_before_sl: null
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.945
hypothetical_outcome: null
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-2195 WHOSRIGHT

Coin: [[WHOSRIGHT-3411b94d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/72=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $40,306 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/72=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 14.641%, max drawdown -0.984%, 30m change None%, first touch None, hypothetical exit BREAKEVEN -2.945% → tracking
