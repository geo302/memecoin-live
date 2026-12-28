---
near_miss: "NM-3852"
symbol: "ZPAD"
contract: "0x0f2d52e404Ed6891316841aA7FeCf9A7665D8013"
detected_at: "2026-12-23T08:40:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/67=1.13 (need >=2)"
margin_diff: -0.866
margin_diff_pct: -43.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.43
max_drawdown_pct: 0.0
chg_30m_pct: 7.43
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.303
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3852 ZPAD

Coin: [[ZPAD-0f2d8013]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/67=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $42,241 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/67=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.43%, max drawdown 0.0%, 30m change 7.43%, first touch neither, hypothetical exit F6_TIME 5.303% → WIN
