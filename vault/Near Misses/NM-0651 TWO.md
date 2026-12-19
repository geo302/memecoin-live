---
near_miss: "NM-0651"
symbol: "TWO"
contract: "0x1E1Af7b7ACdA0be5cdfd2601F492C2d1cC14617d"
detected_at: "2026-12-13T15:24:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/47=1.77 (need >=2)"
margin_diff: -0.234
margin_diff_pct: -11.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.801
max_drawdown_pct: -6.055
chg_30m_pct: -6.055
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.916
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0651 TWO

Coin: [[TWO-1e1a617d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/47=1.77 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +620% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.44 (need >=0.82)
- [[Rule F3]] PASS: liq $25,805 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/47=1.77 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.801%, max drawdown -6.055%, 30m change -6.055%, first touch neither, hypothetical exit F6_TIME -7.916% → LOSS
