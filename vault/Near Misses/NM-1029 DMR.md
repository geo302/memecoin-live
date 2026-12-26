---
near_miss: "NM-1029"
symbol: "DMR"
contract: "0x24d694418C47130551483AC74A0Dd048E2605770"
detected_at: "2026-12-16T05:42:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/64=1.23 (need >=2)"
margin_diff: -0.766
margin_diff_pct: -38.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.214
max_drawdown_pct: -9.0
chg_30m_pct: -9.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.802
hypothetical_outcome: "LOSS"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1029 DMR

Coin: [[DMR-24d65770]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/64=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $33,926 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/64=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.214%, max drawdown -9.0%, 30m change -9.0%, first touch neither, hypothetical exit F6_TIME -10.802% → LOSS
