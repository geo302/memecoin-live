---
near_miss: "NM-3964"
symbol: "VIOLET"
contract: "0xe88FAdFcc2f2c07E3Cd4e262402955a2f56Fae5f"
detected_at: "2026-12-23T15:46:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/81=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -13.562
chg_30m_pct: -13.562
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.274
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3964 VIOLET

Coin: [[VIOLET-e88fae5f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/81=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +190% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.23 (need >=0.82)
- [[Rule F3]] PASS: liq $39,004 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/81=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -13.562%, 30m change -13.562%, first touch SL, hypothetical exit STOP -15.274% → LOSS
