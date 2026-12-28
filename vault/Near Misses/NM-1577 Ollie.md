---
near_miss: "NM-1577"
symbol: "Ollie"
contract: "0x0d611dB7A6A1E93C2c4FfDC5DE70f2Edb27bcdB4"
detected_at: "2026-12-17T19:52:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/66=1.11 (need >=2)"
margin_diff: -0.894
margin_diff_pct: -44.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.129
max_drawdown_pct: 0.0
chg_30m_pct: 36.129
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.433
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1577 Ollie

Coin: [[Ollie-0d61cdb4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/66=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $36,735 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/66=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.129%, max drawdown 0.0%, 30m change 36.129%, first touch TP, hypothetical exit TP 33.433% → WIN
