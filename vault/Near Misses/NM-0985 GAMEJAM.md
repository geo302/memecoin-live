---
near_miss: "NM-0985"
symbol: "GAMEJAM"
contract: "0xeb7cD6d278c5C2F76888eFD2c0B7d998c0B53B0b"
detected_at: "2026-12-16T02:20:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/65=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.557
max_drawdown_pct: -2.268
chg_30m_pct: 18.557
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.209
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0985 GAMEJAM

Coin: [[GAMEJAM-eb7c3b0b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/65=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,848 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/65=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.557%, max drawdown -2.268%, 30m change 18.557%, first touch neither, hypothetical exit TIME_30M 16.209% → WIN
