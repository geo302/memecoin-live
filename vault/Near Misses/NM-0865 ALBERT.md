---
near_miss: "NM-0865"
symbol: "ALBERT"
contract: "0x65FcE36C3689be56b25C258CD2eE1dAb77295ee5"
detected_at: "2026-12-15T17:04:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/89=1.06 (need >=2)"
margin_diff: -0.944
margin_diff_pct: -47.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.509
chg_30m_pct: -0.509
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.479
hypothetical_outcome: "LOSS"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0865 ALBERT

Coin: [[ALBERT-65fc5ee5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/89=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $36,379 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/89=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.509%, 30m change -0.509%, first touch neither, hypothetical exit F6_TIME -2.479% → LOSS
