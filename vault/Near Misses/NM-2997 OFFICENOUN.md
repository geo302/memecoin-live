---
near_miss: "NM-2997"
symbol: "OFFICENOUN"
contract: "0x90d65Ea58b1A1970076361450b6a9Ade2874Eb1c"
detected_at: "2026-12-21T01:26:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/58=1.22 (need >=2)"
margin_diff: -0.776
margin_diff_pct: -38.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.074
max_drawdown_pct: 0.0
chg_30m_pct: 24.074
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.617
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2997 OFFICENOUN

Coin: [[OFFICENOUN-90d6eb1c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/58=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $38,484 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/58=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.074%, max drawdown 0.0%, 30m change 24.074%, first touch TP, hypothetical exit TP 21.617% → WIN
