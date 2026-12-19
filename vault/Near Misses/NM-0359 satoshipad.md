---
near_miss: "NM-0359"
symbol: "satoshipad"
contract: "0xEf8615915b46B89B6C62Da61B0Bdf4963C1ce885"
detected_at: "2026-12-10T02:13:48-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.21
margin_diff_pct: -25.61
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.538
max_drawdown_pct: 0.0
chg_30m_pct: 14.538
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.27
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0359 satoshipad

Coin: [[satoshipad-ef86e885]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +190% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,348 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 85/41=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.538%, max drawdown 0.0%, 30m change 14.538%, first touch neither, hypothetical exit TIME_30M 12.27% → WIN
