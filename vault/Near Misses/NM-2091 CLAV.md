---
near_miss: "NM-2091"
symbol: "CLAV"
contract: "0x4eaA5D359D6af3b985938ec2FAff6Fd2F6516585"
detected_at: "2026-12-19T02:10:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/63=1.11 (need >=2)"
margin_diff: -0.889
margin_diff_pct: -44.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.542
max_drawdown_pct: 0.0
chg_30m_pct: 35.542
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.441
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2091 CLAV

Coin: [[CLAV-4eaa6585]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/63=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $39,526 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/63=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.542%, max drawdown 0.0%, 30m change 35.542%, first touch TP, hypothetical exit TP 31.441% → WIN
