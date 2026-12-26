---
near_miss: "NM-2076"
symbol: "Santa"
contract: "0x075011049E635AA19b6A5B23994A58Ec410B718E"
detected_at: "2026-12-19T01:17:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 107/72=1.49 (need >=2)"
margin_diff: -0.514
margin_diff_pct: -25.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.359
chg_30m_pct: -10.359
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.134
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2076 Santa

Coin: [[Santa-0750718e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 107/72=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +641% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.43 (need >=0.82)
- [[Rule F3]] PASS: liq $27,712 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 107/72=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.359%, 30m change -10.359%, first touch SL, hypothetical exit STOP -12.134% → LOSS
