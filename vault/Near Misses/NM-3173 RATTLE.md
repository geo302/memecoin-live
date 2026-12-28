---
near_miss: "NM-3173"
symbol: "RATTLE"
contract: "0xE103f172387c19f515E605d4fb64dA1dBe0DCcCC"
detected_at: "2026-12-21T13:57:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 352/234=1.50 (need >=2)"
margin_diff: -0.496
margin_diff_pct: -24.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.296
max_drawdown_pct: -10.737
chg_30m_pct: 20.154
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.464
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3173 RATTLE

Coin: [[RATTLE-e103cccc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 352/234=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.32% (need +50..+300), 1h +301% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.54 (need >=0.82)
- [[Rule F3]] PASS: liq $35,703 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 352/234=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 32.1%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 50.296%, max drawdown -10.737%, 30m change 20.154%, first touch TP, hypothetical exit TP 33.464% → WIN
