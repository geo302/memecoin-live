---
near_miss: "NM-2189"
symbol: "WHOSRIGHT"
contract: "0x8a37f434dFa8Cf52EBb2F30A694a242702F101B3"
detected_at: "2026-12-19T06:42:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 123/75=1.64 (need >=2)"
margin_diff: -0.36
margin_diff_pct: -18.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.275
chg_30m_pct: -2.86
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.052
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2189 WHOSRIGHT

Coin: [[WHOSRIGHT-8a3701b3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 123/75=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +205% (need +50..+300), 1h +1041% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.73 (need >=0.82)
- [[Rule F3]] PASS: liq $34,431 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 123/75=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.275%, 30m change -2.86%, first touch SL, hypothetical exit STOP -12.052% → LOSS
