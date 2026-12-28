---
near_miss: "NM-1239"
symbol: "POICHONK"
contract: "0x696b46e38906e496E49934dA0d8A6A0a87DC6827"
detected_at: "2026-12-16T22:50:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/56=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.793
max_drawdown_pct: -0.902
chg_30m_pct: 18.793
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.441
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1239 POICHONK

Coin: [[POICHONK-696b6827]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/56=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,826 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/56=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.793%, max drawdown -0.902%, 30m change 18.793%, first touch neither, hypothetical exit TIME_30M 16.441% → WIN
