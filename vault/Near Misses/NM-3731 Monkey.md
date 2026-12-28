---
near_miss: "NM-3731"
symbol: "Monkey"
contract: "0xb88d2b46D0215306da5D5C4D46F9dFa47b727F5d"
detected_at: "2026-12-23T00:59:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/71=1.11 (need >=2)"
margin_diff: -0.887
margin_diff_pct: -44.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.086
max_drawdown_pct: 0.0
chg_30m_pct: 40.086
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.312
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3731 Monkey

Coin: [[Monkey-b88d7f5d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/71=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $38,621 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/71=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.086%, max drawdown 0.0%, 30m change 40.086%, first touch TP, hypothetical exit TP 37.312% → WIN
