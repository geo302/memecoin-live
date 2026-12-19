---
near_miss: "NM-1908"
symbol: "AGI"
contract: "0xbB82AF6E158290bE55bBE96162a574fe68EdF4B9"
detected_at: "2026-12-18T16:56:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/76=1.11 (need >=2)"
margin_diff: -0.895
margin_diff_pct: -44.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.076
chg_30m_pct: -4.171
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.069
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1908 AGI

Coin: [[AGI-bb82f4b9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/76=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +243% (need +50..+300), 1h +243% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $42,192 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/76=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.076%, 30m change -4.171%, first touch neither, hypothetical exit F6_TIME -6.069% → LOSS
