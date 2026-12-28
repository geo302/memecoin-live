---
near_miss: "NM-4464"
symbol: "Jasmine"
contract: "0xDa66288825488F6B87dE68d1E8f06BD72f0F1C57"
detected_at: "2026-12-24T20:29:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/65=1.28 (need >=2)"
margin_diff: -0.723
margin_diff_pct: -36.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.567
max_drawdown_pct: 0.0
chg_30m_pct: 29.567
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.469
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4464 Jasmine

Coin: [[Jasmine-da661c57]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/65=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $39,534 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/65=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.567%, max drawdown 0.0%, 30m change 29.567%, first touch TP, hypothetical exit TP 24.469% → WIN
