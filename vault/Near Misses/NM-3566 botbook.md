---
near_miss: "NM-3566"
symbol: "botbook"
contract: "0x20a9107Bd20A2ec324CC0Fa2482E069A4FbEe7b2"
detected_at: "2026-12-22T14:42:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/58=1.38 (need >=2)"
margin_diff: -0.621
margin_diff_pct: -31.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.876
max_drawdown_pct: -5.917
chg_30m_pct: -5.917
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.78
hypothetical_outcome: "LOSS"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3566 botbook

Coin: [[botbook-20a9e7b2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/58=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $40,867 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/58=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.876%, max drawdown -5.917%, 30m change -5.917%, first touch neither, hypothetical exit F6_TIME -7.78% → LOSS
