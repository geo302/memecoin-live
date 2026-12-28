---
near_miss: "NM-2989"
symbol: "BETKOIN"
contract: "0x788071B25A94cD4a44Eb6F090452a42262e2A8E2"
detected_at: "2026-12-21T00:50:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/69=1.06 (need >=2)"
margin_diff: -0.942
margin_diff_pct: -47.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -22.707
chg_30m_pct: -22.707
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.238
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2989 BETKOIN

Coin: [[BETKOIN-7880a8e2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/69=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,943 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/69=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -22.707%, 30m change -22.707%, first touch SL, hypothetical exit STOP -24.238% → LOSS
