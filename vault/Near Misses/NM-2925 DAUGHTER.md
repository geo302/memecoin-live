---
near_miss: "NM-2925"
symbol: "DAUGHTER"
contract: "0x436F18930189E6C54eff0d2Ddec7FB99f7f961Aa"
detected_at: "2026-12-20T20:13:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/85=1.01 (need >=2)"
margin_diff: -0.988
margin_diff_pct: -49.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.571
chg_30m_pct: -5.571
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.44
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2925 DAUGHTER

Coin: [[DAUGHTER-436f61aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/85=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $41,101 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/85=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.571%, 30m change -5.571%, first touch neither, hypothetical exit F6_TIME -7.44% → LOSS
