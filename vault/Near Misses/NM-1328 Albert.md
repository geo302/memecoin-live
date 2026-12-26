---
near_miss: "NM-1328"
symbol: "Albert"
contract: "0x7b919622a7988822ACb1469Ab6202dB323AFe954"
detected_at: "2026-12-17T05:15:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/68=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.476
max_drawdown_pct: -11.302
chg_30m_pct: 2.476
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.058
hypothetical_outcome: "LOSS"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1328 Albert

Coin: [[Albert-7b91e954]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/68=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $36,568 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/68=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.476%, max drawdown -11.302%, 30m change 2.476%, first touch SL, hypothetical exit STOP -13.058% → LOSS
