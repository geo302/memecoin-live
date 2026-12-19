---
near_miss: "NM-1275"
symbol: "TOYS"
contract: "0x38D9778F7F5F198A6739eac4E83B80542AD06cb6"
detected_at: "2026-12-17T01:46:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/58=1.24 (need >=2)"
margin_diff: -0.759
margin_diff_pct: -37.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.924
max_drawdown_pct: 0.0
chg_30m_pct: 21.924
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.509
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1275 TOYS

Coin: [[TOYS-38d96cb6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/58=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $34,598 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/58=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.924%, max drawdown 0.0%, 30m change 21.924%, first touch TP, hypothetical exit TP 19.509% → WIN
