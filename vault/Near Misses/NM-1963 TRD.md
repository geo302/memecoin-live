---
near_miss: "NM-1963"
symbol: "TRD"
contract: "0x70d6DFA17153eCf1930a6018F37bdf6351E731FC"
detected_at: "2026-12-18T19:53:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/102=1.01 (need >=2)"
margin_diff: -0.99
margin_diff_pct: -49.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.263
max_drawdown_pct: 0.0
chg_30m_pct: 2.263
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.238
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1963 TRD

Coin: [[TRD-70d631fc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/102=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $41,502 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/102=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.263%, max drawdown 0.0%, 30m change 2.263%, first touch neither, hypothetical exit F6_TIME 0.238% → WIN
