---
near_miss: "NM-2768"
symbol: "NISEAI"
contract: "0x581BC5AF39b849abe833A8a831b610Da424F877a"
detected_at: "2026-12-20T12:27:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/60=1.12 (need >=2)"
margin_diff: -0.883
margin_diff_pct: -44.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.937
max_drawdown_pct: 0.0
chg_30m_pct: 4.937
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.859
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2768 NISEAI

Coin: [[NISEAI-581b877a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/60=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $36,556 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/60=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.937%, max drawdown 0.0%, 30m change 4.937%, first touch neither, hypothetical exit F6_TIME 2.859% → WIN
