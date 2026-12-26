---
near_miss: "NM-0488"
symbol: "BINARY"
contract: "0x6553De96Ba3762C8463BA917022D0708E105E6ef"
detected_at: "2026-12-12T14:11:52-05:00"
failed_check: "F1"
failed_detail: "5m +395% (need +50..+300), 1h +395% (need <= +3500)"
margin_diff: 95.0
margin_diff_pct: 31.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.724
max_drawdown_pct: 0.0
chg_30m_pct: 24.859
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.214
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0488 BINARY

Coin: [[BINARY-6553e6ef]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +395% (need +50..+300), 1h +395% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +395% (need +50..+300), 1h +395% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $21,108 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/27=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.724%, max drawdown 0.0%, 30m change 24.859%, first touch TP, hypothetical exit TP 24.214% → WIN
