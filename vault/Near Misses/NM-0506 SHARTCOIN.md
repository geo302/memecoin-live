---
near_miss: "NM-0506"
symbol: "SHARTCOIN"
contract: "0xd77C0716e7C666eF08404176bf11072906C5a587"
detected_at: "2026-12-12T16:31:45-05:00"
failed_check: "F1"
failed_detail: "5m +431% (need +50..+300), 1h +431% (need <= +3500)"
margin_diff: 131.0
margin_diff_pct: 43.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.369
max_drawdown_pct: 0.0
chg_30m_pct: 17.65
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.873
hypothetical_outcome: "LOSS"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0506 SHARTCOIN

Coin: [[SHARTCOIN-d77ca587]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +431% (need +50..+300), 1h +431% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +431% (need +50..+300), 1h +431% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $21,965 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/26=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.369%, max drawdown 0.0%, 30m change 17.65%, first touch neither, hypothetical exit BREAKEVEN -1.873% → LOSS
