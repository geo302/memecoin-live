---
near_miss: "NM-1941"
symbol: "e/opt"
contract: "0xA7B1b770e316eEE80F6323eFEE93fcAA330D3188"
detected_at: "2026-12-18T18:49:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/57=1.16 (need >=2)"
margin_diff: -0.842
margin_diff_pct: -42.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.257
max_drawdown_pct: 0.0
chg_30m_pct: 39.257
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.5
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1941 eopt

Coin: [[eopt-a7b13188]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/57=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,081 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/57=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.257%, max drawdown 0.0%, 30m change 39.257%, first touch TP, hypothetical exit TP 36.5% → WIN
