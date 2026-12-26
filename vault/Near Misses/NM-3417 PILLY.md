---
near_miss: "NM-3417"
symbol: "PILLY"
contract: "0x2F454E71d16B0fDeFe46e2dC634934FffcCEa6F4"
detected_at: "2026-12-22T05:10:00-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/50=1.30 (need >=2)"
margin_diff: -0.7
margin_diff_pct: -35.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.003
max_drawdown_pct: -1.076
chg_30m_pct: 8.003
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.864
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3417 PILLY

Coin: [[PILLY-2f45a6f4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/50=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,253 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/50=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.003%, max drawdown -1.076%, 30m change 8.003%, first touch neither, hypothetical exit F6_TIME 5.864% → WIN
