---
near_miss: "NM-1083"
symbol: "SHIBA"
contract: "0xcc2171E8e4a528f1a72d39b65A9d505CD20C7cC1"
detected_at: "2026-12-16T10:44:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/79=1.06 (need >=2)"
margin_diff: -0.937
margin_diff_pct: -46.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.953
max_drawdown_pct: 0.0
chg_30m_pct: 13.953
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.697
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1083 SHIBA

Coin: [[SHIBA-cc217cc1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/79=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $31,380 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/79=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.953%, max drawdown 0.0%, 30m change 13.953%, first touch neither, hypothetical exit TIME_30M 11.697% → WIN
