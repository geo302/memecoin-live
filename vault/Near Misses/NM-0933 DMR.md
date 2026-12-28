---
near_miss: "NM-0933"
symbol: "DMR"
contract: "0xB9125b9D13413e9a9e86ED52E485D54AdddE8053"
detected_at: "2026-12-15T22:30:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/70=1.23 (need >=2)"
margin_diff: -0.771
margin_diff_pct: -38.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.279
max_drawdown_pct: 0.0
chg_30m_pct: 22.279
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.857
hypothetical_outcome: "WIN"
smart_wallet_count: 3
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0933 DMR

Coin: [[DMR-b9128053]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/70=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $34,061 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/70=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.279%, max drawdown 0.0%, 30m change 22.279%, first touch TP, hypothetical exit TP 19.857% → WIN
