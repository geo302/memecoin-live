---
near_miss: "NM-0590"
symbol: "SHIB"
contract: "0x221b2fBF7b365f0E35170331e34ae217e96e664c"
detected_at: "2026-12-13T06:05:09-05:00"
failed_check: "F1"
failed_detail: "5m +448% (need +50..+300), 1h +448% (need <= +3500)"
margin_diff: 148.0
margin_diff_pct: 49.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.203
max_drawdown_pct: 0.0
chg_30m_pct: 25.147
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.704
hypothetical_outcome: "WIN"
smart_wallet_count: 20
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0590 SHIB

Coin: [[SHIB-221b664c]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +448% (need +50..+300), 1h +448% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +448% (need +50..+300), 1h +448% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $22,431 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/25=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.203%, max drawdown 0.0%, 30m change 25.147%, first touch TP, hypothetical exit TP 23.704% → WIN
