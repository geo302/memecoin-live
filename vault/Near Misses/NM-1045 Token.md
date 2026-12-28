---
near_miss: "NM-1045"
symbol: "Token"
contract: "0x1348F021E7F5B1a08590415A6b200834a64Fc7C9"
detected_at: "2026-12-16T06:51:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/78=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.425
max_drawdown_pct: 0.0
chg_30m_pct: 22.425
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.001
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1045 Token

Coin: [[Token-1348c7c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/78=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $29,304 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/78=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.425%, max drawdown 0.0%, 30m change 22.425%, first touch TP, hypothetical exit TP 20.001% → WIN
