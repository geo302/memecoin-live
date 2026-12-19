---
near_miss: "NM-1820"
symbol: "WALTER"
contract: "0x6a2FB2ed29672BC02184c019025F0baE219cBcd8"
detected_at: "2026-12-18T12:44:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/55=1.58 (need >=2)"
margin_diff: -0.418
margin_diff_pct: -20.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.6
max_drawdown_pct: -8.148
chg_30m_pct: -8.148
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.966
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1820 WALTER

Coin: [[WALTER-6a2fbcd8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/55=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +295% (need +50..+300), 1h +638% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.33 (need >=0.82)
- [[Rule F3]] PASS: liq $26,465 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/55=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.6%, max drawdown -8.148%, 30m change -8.148%, first touch neither, hypothetical exit F6_TIME -9.966% → LOSS
