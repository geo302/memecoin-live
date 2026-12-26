---
near_miss: "NM-3028"
symbol: "MIRIN"
contract: "0x4a29F2cF4Ce3DC90586F20AFeBCDe185d6aa2cDB"
detected_at: "2026-12-21T04:43:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/74=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.509
max_drawdown_pct: 0.0
chg_30m_pct: 2.843
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.807
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3028 MIRIN

Coin: [[MIRIN-4a292cdb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/74=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +194% (need +50..+300), 1h +194% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $38,602 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/74=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.509%, max drawdown 0.0%, 30m change 2.843%, first touch neither, hypothetical exit F6_TIME 0.807% → WIN
