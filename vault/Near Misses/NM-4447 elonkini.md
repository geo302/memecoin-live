---
near_miss: "NM-4447"
symbol: "elonkini"
contract: "0x7ad081478492bd4Ec88d813018986e1D76a25941"
detected_at: "2026-12-24T19:23:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/59=1.14 (need >=2)"
margin_diff: -0.864
margin_diff_pct: -43.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.067
max_drawdown_pct: -17.821
chg_30m_pct: 12.067
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.448
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4447 elonkini

Coin: [[elonkini-7ad05941]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/59=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +235% (need +50..+300), 1h +235% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $42,910 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/59=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.067%, max drawdown -17.821%, 30m change 12.067%, first touch SL, hypothetical exit STOP -19.448% → LOSS
