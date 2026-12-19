---
near_miss: "NM-0639"
symbol: "kot"
contract: "0x1064820c86eA3e3ccE5fE24C1F4623185BF32386"
detected_at: "2026-12-13T13:24:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/51=1.69 (need >=2)"
margin_diff: -0.314
margin_diff_pct: -15.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.333
chg_30m_pct: -1.333
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.287
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0639 kot

Coin: [[kot-10642386]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/51=1.69 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +86.78% (need +50..+300), 1h +623% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.50 (need >=0.82)
- [[Rule F3]] PASS: liq $25,848 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/51=1.69 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.333%, 30m change -1.333%, first touch neither, hypothetical exit F6_TIME -3.287% → LOSS
