---
near_miss: "NM-5312"
symbol: "OFFLINE"
contract: "0xf68160bf97e551Acb030878C336B0EAc4Ac097E2"
detected_at: "2026-12-26T21:59:16-05:00"
failed_check: "F1"
failed_detail: "5m +321% (need +50..+300), 1h +321% (need <= +3500)"
margin_diff: 21.0
margin_diff_pct: 7.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.247
max_drawdown_pct: 0.0
chg_30m_pct: 14.308
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.045
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-5312 OFFLINE

Coin: [[OFFLINE-f68197e2]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +321% (need +50..+300), 1h +321% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +321% (need +50..+300), 1h +321% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $21,069 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 73/29=2.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.247%, max drawdown 0.0%, 30m change 14.308%, first touch neither, hypothetical exit TIME_30M 12.045% → WIN
