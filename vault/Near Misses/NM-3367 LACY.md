---
near_miss: "NM-3367"
symbol: "LACY"
contract: "0x1b15e2B3e85B4b11A53E895fB35198Ae1D972E6c"
detected_at: "2026-12-22T02:29:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/56=1.34 (need >=2)"
margin_diff: -0.661
margin_diff_pct: -33.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.848
max_drawdown_pct: 0.0
chg_30m_pct: 22.848
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.416
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3367 LACY

Coin: [[LACY-1b152e6c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/56=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $37,543 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/56=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.848%, max drawdown 0.0%, 30m change 22.848%, first touch TP, hypothetical exit TP 20.416% → WIN
