---
near_miss: "NM-3172"
symbol: "SOLC"
contract: "0x70f3362F3CBD14e089a0172459E59B02930C0A51"
detected_at: "2026-12-21T13:54:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/52=1.37 (need >=2)"
margin_diff: -0.635
margin_diff_pct: -31.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.329
max_drawdown_pct: 0.0
chg_30m_pct: 29.329
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.768
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3172 SOLC

Coin: [[SOLC-70f30a51]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/52=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,286 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/52=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.329%, max drawdown 0.0%, 30m change 29.329%, first touch TP, hypothetical exit TP 26.768% → WIN
