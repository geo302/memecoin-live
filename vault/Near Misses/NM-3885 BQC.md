---
near_miss: "NM-3885"
symbol: "BQC"
contract: "0xDB43A9E90F0C6C999a7DaD48dB7902a93575CCcc"
detected_at: "2026-12-23T10:30:22-05:00"
failed_check: "F3"
failed_detail: "liq $15,713 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -4287
margin_diff_pct: -21.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.008
max_drawdown_pct: -82.711
chg_30m_pct: -82.711
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -18.666
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-3885 BQC

Coin: [[BQC-db43cccc]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $15,713 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +542% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.00 (need >=0.82)
- [[Rule F3]] FAIL: liq $15,713 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 232/115=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.008%, max drawdown -82.711%, 30m change -82.711%, first touch SL, hypothetical exit STOP -18.666% → LOSS
