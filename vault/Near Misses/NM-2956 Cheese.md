---
near_miss: "NM-2956"
symbol: "Cheese"
contract: "0x4c9698D5F46eCF85B392E46fe83d0Ee4bDb870Bf"
detected_at: "2026-12-20T22:10:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/80=1.14 (need >=2)"
margin_diff: -0.863
margin_diff_pct: -43.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -13.34
chg_30m_pct: -13.34
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.056
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2956 Cheese

Coin: [[Cheese-4c9670bf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/80=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +268% (need +50..+300), 1h +268% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $43,434 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/80=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -13.34%, 30m change -13.34%, first touch SL, hypothetical exit STOP -15.056% → LOSS
