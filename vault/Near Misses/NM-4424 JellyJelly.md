---
near_miss: "NM-4424"
symbol: "JellyJelly"
contract: "0xE025a4FdFfd3B4f4FAfcd99472b6cBAE7597AE61"
detected_at: "2026-12-24T18:10:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/67=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.911
max_drawdown_pct: -12.101
chg_30m_pct: 12.911
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.842
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4424 JellyJelly

Coin: [[JellyJelly-e025ae61]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/67=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +237% (need +50..+300), 1h +237% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $43,079 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/67=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.911%, max drawdown -12.101%, 30m change 12.911%, first touch SL, hypothetical exit STOP -13.842% → LOSS
