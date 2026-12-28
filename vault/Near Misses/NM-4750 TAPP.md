---
near_miss: "NM-4750"
symbol: "TAPP"
contract: "0x9656a1D7D60a331D5daa29E15cF8F3eDE988B44c"
detected_at: "2026-12-25T14:53:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/48=1.48 (need >=2)"
margin_diff: -0.521
margin_diff_pct: -26.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 53.122
max_drawdown_pct: 0.0
chg_30m_pct: 53.122
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 46.708
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4750 TAPP

Coin: [[TAPP-9656b44c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/48=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +208% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $41,617 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/48=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 53.122%, max drawdown 0.0%, 30m change 53.122%, first touch TP, hypothetical exit TP 46.708% → WIN
