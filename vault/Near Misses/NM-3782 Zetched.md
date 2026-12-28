---
near_miss: "NM-3782"
symbol: "Zetched"
contract: "0x8fBE191C84454DE7fD7F86520252a554B2d4215F"
detected_at: "2026-12-23T03:55:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/58=1.34 (need >=2)"
margin_diff: -0.655
margin_diff_pct: -32.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.112
max_drawdown_pct: 0.0
chg_30m_pct: 42.112
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.362
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3782 Zetched

Coin: [[Zetched-8fbe215f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/58=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $39,070 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/58=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.112%, max drawdown 0.0%, 30m change 42.112%, first touch TP, hypothetical exit TP 24.362% → WIN
