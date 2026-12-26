---
near_miss: "NM-2205"
symbol: "INUTILITY"
contract: "0x5F1521471D36Ce4A8B70993097658a694cadc7C9"
detected_at: "2026-12-19T07:30:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/73=1.11 (need >=2)"
margin_diff: -0.89
margin_diff_pct: -44.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.617
max_drawdown_pct: 0.0
chg_30m_pct: 14.622
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.209
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2205 INUTILITY

Coin: [[INUTILITY-5f15c7c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/73=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/73=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.617%, max drawdown 0.0%, 30m change 14.622%, first touch TP, hypothetical exit TP 19.209% → WIN
