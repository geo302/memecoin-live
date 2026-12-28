---
near_miss: "NM-0691"
symbol: "h/Lodger"
contract: "0x74dfBe1d2072062d929e0739200DfD7bCA174Fc3"
detected_at: "2026-12-14T02:42:35-05:00"
failed_check: "F1"
failed_detail: "5m +526% (need +50..+300), 1h +526% (need <= +3500)"
margin_diff: 226.0
margin_diff_pct: 75.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.302
max_drawdown_pct: -5.964
chg_30m_pct: 14.385
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -5.887
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0691 hLodger

Coin: [[hLodger-74df4fc3]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +526% (need +50..+300), 1h +526% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +526% (need +50..+300), 1h +526% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $24,131 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/28=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.302%, max drawdown -5.964%, 30m change 14.385%, first touch neither, hypothetical exit BREAKEVEN -5.887% → LOSS
