---
near_miss: "NM-3052"
symbol: "COLONY"
contract: "0x8AaBB6383aC2080D49bAc2CD686858c71E3eC23F"
detected_at: "2026-12-21T06:15:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/76=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -20.565
chg_30m_pct: -20.565
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.138
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3052 COLONY

Coin: [[COLONY-8aabc23f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/76=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $41,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/76=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -20.565%, 30m change -20.565%, first touch SL, hypothetical exit STOP -22.138% → LOSS
