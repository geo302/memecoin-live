---
near_miss: "NM-1611"
symbol: "SINGULARIT"
contract: "0x0976F32B8a19dc79020b75261E67cd3A9325FdfB"
detected_at: "2026-12-17T22:34:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/63=1.13 (need >=2)"
margin_diff: -0.873
margin_diff_pct: -43.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.788
max_drawdown_pct: 0.0
chg_30m_pct: 32.253
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.099
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1611 SINGULARIT

Coin: [[SINGULARIT-0976fdfb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/63=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,139 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/63=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.788%, max drawdown 0.0%, 30m change 32.253%, first touch TP, hypothetical exit TP 33.099% → WIN
