---
near_miss: "NM-1971"
symbol: "Clavicular"
contract: "0x69ECcd6Ab46584950C48BAfd5fDcbDf5e5015502"
detected_at: "2026-12-18T20:20:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/59=1.19 (need >=2)"
margin_diff: -0.814
margin_diff_pct: -40.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.365
max_drawdown_pct: 0.0
chg_30m_pct: 38.365
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.199
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1971 Clavicular

Coin: [[Clavicular-69ec5502]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/59=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $38,496 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/59=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.365%, max drawdown 0.0%, 30m change 38.365%, first touch TP, hypothetical exit TP 21.199% → WIN
