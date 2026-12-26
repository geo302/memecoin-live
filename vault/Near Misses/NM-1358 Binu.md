---
near_miss: "NM-1358"
symbol: "Binu"
contract: "0x8E9A45E5A4f3485C75E6F34D6C0daE4b7161B238"
detected_at: "2026-12-17T06:54:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/67=1.21 (need >=2)"
margin_diff: -0.791
margin_diff_pct: -39.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.816
max_drawdown_pct: 0.0
chg_30m_pct: 22.237
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.364
hypothetical_outcome: "WIN"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1358 Binu

Coin: [[Binu-8e9ab238]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/67=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,193 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/67=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.816%, max drawdown 0.0%, 30m change 22.237%, first touch TP, hypothetical exit TP 21.364% → WIN
