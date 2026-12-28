---
near_miss: "NM-5175"
symbol: "UBERDRIVER"
contract: "0x7C283fF598de0F44d417338038a3eD4219114496"
detected_at: "2026-12-26T14:29:06-05:00"
failed_check: "F3"
failed_detail: "liq $20,000 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: 0
margin_diff_pct: 0.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.01
max_drawdown_pct: -1.662
chg_30m_pct: 16.45
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.119
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "win"]
---
# Near miss NM-5175 UBERDRIVER

Coin: [[UBERDRIVER-7c284496]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $20,000 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +279% (need +50..+300), 1h +279% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] FAIL: liq $20,000 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 64/24=2.67 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.01%, max drawdown -1.662%, 30m change 16.45%, first touch TP, hypothetical exit TP 43.119% → WIN
