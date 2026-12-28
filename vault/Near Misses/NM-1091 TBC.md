---
near_miss: "NM-1091"
symbol: "TBC"
contract: "0x8b70228133943cA25470b4AC03B6700AAa53C0e7"
detected_at: "2026-12-16T11:35:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/72=1.07 (need >=2)"
margin_diff: -0.931
margin_diff_pct: -46.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.673
max_drawdown_pct: 0.0
chg_30m_pct: 13.062
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.823
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1091 TBC

Coin: [[TBC-8b70c0e7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/72=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $30,450 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/72=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.673%, max drawdown 0.0%, 30m change 13.062%, first touch neither, hypothetical exit TIME_30M 10.823% → WIN
