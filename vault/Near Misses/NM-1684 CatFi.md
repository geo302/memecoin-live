---
near_miss: "NM-1684"
symbol: "CatFi"
contract: "0x662a868EA58bD1110478E8126d33aC55192d2b4A"
detected_at: "2026-12-18T04:10:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/80=0.99 (need >=2)"
margin_diff: -1.012
margin_diff_pct: -50.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.318
max_drawdown_pct: -0.923
chg_30m_pct: 19.318
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.955
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1684 CatFi

Coin: [[CatFi-662a2b4a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/80=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $34,802 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/80=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.318%, max drawdown -0.923%, 30m change 19.318%, first touch neither, hypothetical exit TIME_30M 16.955% → WIN
