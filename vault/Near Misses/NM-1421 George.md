---
near_miss: "NM-1421"
symbol: "George"
contract: "0x569b9830C44A01C65efe3C3f80504e92DA9B3d3F"
detected_at: "2026-12-17T10:53:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/66=1.14 (need >=2)"
margin_diff: -0.864
margin_diff_pct: -43.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.683
max_drawdown_pct: 0.0
chg_30m_pct: 17.037
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.719
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1421 George

Coin: [[George-569b3d3f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/66=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,106 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/66=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.683%, max drawdown 0.0%, 30m change 17.037%, first touch neither, hypothetical exit TIME_30M 14.719% → WIN
