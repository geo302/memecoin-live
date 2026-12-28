---
near_miss: "NM-2327"
symbol: "SixM"
contract: "0x1e0D4AdcE9a88d973692692cF81d56B8E30d5BA8"
detected_at: "2026-12-19T13:24:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/59=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.258
max_drawdown_pct: -14.277
chg_30m_pct: 10.258
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.975
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2327 SixM

Coin: [[SixM-1e0d5ba8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/59=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,280 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/59=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.258%, max drawdown -14.277%, 30m change 10.258%, first touch SL, hypothetical exit STOP -15.975% → LOSS
