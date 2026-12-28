---
near_miss: "NM-4907"
symbol: "BIBLE"
contract: "0xa99560A45dB4B406064d7FF130F7dC3f271c6399"
detected_at: "2026-12-25T23:19:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/58=1.38 (need >=2)"
margin_diff: -0.621
margin_diff_pct: -31.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.783
max_drawdown_pct: -12.247
chg_30m_pct: 15.783
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.984
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4907 BIBLE

Coin: [[BIBLE-a9956399]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/58=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +296% (need +50..+300), 1h +296% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $46,610 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/58=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.783%, max drawdown -12.247%, 30m change 15.783%, first touch SL, hypothetical exit STOP -13.984% → LOSS
