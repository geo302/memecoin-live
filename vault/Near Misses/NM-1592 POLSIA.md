---
near_miss: "NM-1592"
symbol: "POLSIA"
contract: "0x18e9badd574a8bAe7f4804D0D80502A75885EB14"
detected_at: "2026-12-17T20:50:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/80=1.10 (need >=2)"
margin_diff: -0.9
margin_diff_pct: -45.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.793
max_drawdown_pct: 0.0
chg_30m_pct: 13.793
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.54
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1592 POLSIA

Coin: [[POLSIA-18e9eb14]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/80=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $37,347 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/80=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.793%, max drawdown 0.0%, 30m change 13.793%, first touch neither, hypothetical exit TIME_30M 11.54% → WIN
