---
near_miss: "NM-1069"
symbol: "AgenC"
contract: "0x8D41a7c3C0CCF33241c7ba05e6a4339A8b1C5E09"
detected_at: "2026-12-16T09:29:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/52=1.10 (need >=2)"
margin_diff: -0.904
margin_diff_pct: -45.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.362
max_drawdown_pct: 0.0
chg_30m_pct: 33.362
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.098
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1069 AgenC

Coin: [[AgenC-8d415e09]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/52=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $30,636 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/52=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.362%, max drawdown 0.0%, 30m change 33.362%, first touch TP, hypothetical exit TP 26.098% → WIN
