---
near_miss: "NM-4187"
symbol: "ZECT"
contract: "0x0c943a3da55dd71aC5Ac095191d8f782533fc890"
detected_at: "2026-12-24T04:37:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/68=1.16 (need >=2)"
margin_diff: -0.838
margin_diff_pct: -41.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.333
max_drawdown_pct: 0.0
chg_30m_pct: 8.333
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.188
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4187 ZECT

Coin: [[ZECT-0c94c890]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/68=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $39,291 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/68=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 6.2%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 8.333%, max drawdown 0.0%, 30m change 8.333%, first touch neither, hypothetical exit F6_TIME 6.188% → WIN
