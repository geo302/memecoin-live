---
near_miss: "NM-4843"
symbol: "PEPE++"
contract: "0xdc6d35fe0606f0f2253F47b1412b50914B086aAe"
detected_at: "2026-12-25T20:10:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/67=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.202
max_drawdown_pct: -5.084
chg_30m_pct: 11.202
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.0
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4843 PEPE

Coin: [[PEPE-dc6d6aae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/67=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +289% (need +50..+300), 1h +289% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $47,041 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/67=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.202%, max drawdown -5.084%, 30m change 11.202%, first touch neither, hypothetical exit TIME_30M 9.0% → WIN
