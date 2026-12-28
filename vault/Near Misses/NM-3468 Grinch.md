---
near_miss: "NM-3468"
symbol: "Grinch"
contract: "0xB6bAf0F548a73a40Ef6A66C083816117FEcc9AcD"
detected_at: "2026-12-22T07:49:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/50=1.26 (need >=2)"
margin_diff: -0.74
margin_diff_pct: -37.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.784
max_drawdown_pct: 0.0
chg_30m_pct: 47.784
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.667
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3468 Grinch

Coin: [[Grinch-b6ba9acd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/50=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $33,082 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/50=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.784%, max drawdown 0.0%, 30m change 47.784%, first touch TP, hypothetical exit TP 31.667% → WIN
