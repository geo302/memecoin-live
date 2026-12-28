---
near_miss: "NM-2943"
symbol: "DAUGHTER"
contract: "0xCBc246e03860DC4DD0fc7d4E59171b27593c7ba9"
detected_at: "2026-12-20T21:20:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/55=1.31 (need >=2)"
margin_diff: -0.691
margin_diff_pct: -34.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.235
max_drawdown_pct: 0.0
chg_30m_pct: 36.029
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.354
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2943 DAUGHTER

Coin: [[DAUGHTER-cbc27ba9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/55=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +138% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $35,230 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/55=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.235%, max drawdown 0.0%, 30m change 36.029%, first touch TP, hypothetical exit TP 27.354% → WIN
