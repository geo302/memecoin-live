---
near_miss: "NM-0643"
symbol: "ANT"
contract: "0x5596840054f559bba11ea7a8BE5F3a73b59887a5"
detected_at: "2026-12-13T14:07:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/50=1.54 (need >=2)"
margin_diff: -0.46
margin_diff_pct: -23.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0643 ANT

Coin: [[ANT-559687a5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/50=1.54 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +277% (need +50..+300), 1h +585% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.40 (need >=0.82)
- [[Rule F3]] PASS: liq $25,162 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/50=1.54 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 0.1%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
