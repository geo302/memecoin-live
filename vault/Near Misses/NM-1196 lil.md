---
near_miss: "NM-1196"
symbol: "lil"
contract: "0xe0e174019245b733D9eA8651214e17906eF6C989"
detected_at: "2026-12-16T19:34:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/53=1.19 (need >=2)"
margin_diff: -0.811
margin_diff_pct: -40.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.012
max_drawdown_pct: -8.212
chg_30m_pct: -2.18
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.117
hypothetical_outcome: "LOSS"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1196 lil

Coin: [[lil-e0e1c989]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/53=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $33,628 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/53=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.012%, max drawdown -8.212%, 30m change -2.18%, first touch neither, hypothetical exit F6_TIME -4.117% → LOSS
