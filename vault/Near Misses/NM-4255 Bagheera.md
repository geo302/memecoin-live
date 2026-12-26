---
near_miss: "NM-4255"
symbol: "Bagheera"
contract: "0x5C329bd05D8a76C32086ECd940caF1B8ACA24981"
detected_at: "2026-12-24T08:17:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/53=1.17 (need >=2)"
margin_diff: -0.83
margin_diff_pct: -41.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.835
max_drawdown_pct: 0.0
chg_30m_pct: 2.835
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.799
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4255 Bagheera

Coin: [[Bagheera-5c324981]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/53=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300), 1h +122% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $35,116 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/53=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.835%, max drawdown 0.0%, 30m change 2.835%, first touch neither, hypothetical exit F6_TIME 0.799% → WIN
