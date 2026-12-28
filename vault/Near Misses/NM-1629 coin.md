---
near_miss: "NM-1629"
symbol: "宮百萬"
contract: "0x27683d70DDf556ec8576F7B9dCdc8E03478A99EF"
detected_at: "2026-12-18T00:00:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/75=1.12 (need >=2)"
margin_diff: -0.88
margin_diff_pct: -44.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.98
max_drawdown_pct: 0.0
chg_30m_pct: 1.184
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.82
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1629 coin

Coin: [[coin-276899ef]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/75=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +231% (need +50..+300), 1h +231% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $39,019 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/75=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.98%, max drawdown 0.0%, 30m change 1.184%, first touch neither, hypothetical exit BREAKEVEN -0.82% → LOSS
