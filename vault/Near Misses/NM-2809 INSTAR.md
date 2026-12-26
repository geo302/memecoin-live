---
near_miss: "NM-2809"
symbol: "INSTAR"
contract: "0xf084f462214b50a08347DaFEA9306bEfB4cb8164"
detected_at: "2026-12-20T14:12:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 153/128=1.20 (need >=2)"
margin_diff: -0.805
margin_diff_pct: -40.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.112
max_drawdown_pct: 0.0
chg_30m_pct: 4.112
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.051
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2809 INSTAR

Coin: [[INSTAR-f0848164]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 153/128=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +836% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.91 (need >=0.82)
- [[Rule F3]] PASS: liq $30,864 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 153/128=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.112%, max drawdown 0.0%, 30m change 4.112%, first touch neither, hypothetical exit F6_TIME 2.051% → WIN
