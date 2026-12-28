---
near_miss: "NM-4265"
symbol: "Christ"
contract: "0x9F85b5a8fd61aC0DDac992A75ae3cBCCc7206EbD"
detected_at: "2026-12-24T08:53:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/62=1.23 (need >=2)"
margin_diff: -0.774
margin_diff_pct: -38.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.867
max_drawdown_pct: -11.98
chg_30m_pct: 11.867
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.723
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4265 Christ

Coin: [[Christ-9f856ebd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/62=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $40,943 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/62=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.867%, max drawdown -11.98%, 30m change 11.867%, first touch SL, hypothetical exit STOP -13.723% → LOSS
