---
near_miss: "NM-2412"
symbol: "OSTR"
contract: "0xc888913B5a86d50f6e8C54BF4D8457c1ce04B686"
detected_at: "2026-12-19T17:54:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/58=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.535
max_drawdown_pct: -1.102
chg_30m_pct: 39.535
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.174
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2412 OSTR

Coin: [[OSTR-c888b686]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/58=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $39,162 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/58=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.535%, max drawdown -1.102%, 30m change 39.535%, first touch TP, hypothetical exit TP 24.174% → WIN
