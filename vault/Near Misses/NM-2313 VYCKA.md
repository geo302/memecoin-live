---
near_miss: "NM-2313"
symbol: "VYCKA"
contract: "0xB39888BA72a352857D5b764e7070Ea463660BFA1"
detected_at: "2026-12-19T12:27:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/51=1.22 (need >=2)"
margin_diff: -0.784
margin_diff_pct: -39.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.933
max_drawdown_pct: 0.0
chg_30m_pct: 24.933
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.459
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2313 VYCKA

Coin: [[VYCKA-b398bfa1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/51=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $37,170 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/51=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.933%, max drawdown 0.0%, 30m change 24.933%, first touch TP, hypothetical exit TP 22.459% → WIN
