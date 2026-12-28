---
near_miss: "NM-1853"
symbol: "WALTER"
contract: "0x55a82bb0e566a72a365d5f3A8AF221BFbCA3557A"
detected_at: "2026-12-18T14:23:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/67=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.111
chg_30m_pct: -5.111
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.99
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1853 WALTER

Coin: [[WALTER-55a8557a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/67=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $39,830 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/67=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.111%, 30m change -5.111%, first touch neither, hypothetical exit F6_TIME -6.99% → LOSS
