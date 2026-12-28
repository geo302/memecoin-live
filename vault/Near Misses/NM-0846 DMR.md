---
near_miss: "NM-0846"
symbol: "DMR"
contract: "0xD4b18c163dab16109051a1F337E5F60Cd2928952"
detected_at: "2026-12-15T15:21:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/85=1.24 (need >=2)"
margin_diff: -0.765
margin_diff_pct: -38.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.186
chg_30m_pct: -2.186
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.123
hypothetical_outcome: "LOSS"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0846 DMR

Coin: [[DMR-d4b18952]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/85=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +272% (need +50..+300), 1h +272% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $40,876 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/85=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.186%, 30m change -2.186%, first touch neither, hypothetical exit F6_TIME -4.123% → LOSS
