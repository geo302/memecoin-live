---
near_miss: "NM-0662"
symbol: "BROK"
contract: "0xd801a1BDd4cc7f7D299AC080f6625E781a602340"
detected_at: "2026-12-13T21:55:19-05:00"
failed_check: "F1"
failed_detail: "5m +9.83% (need +50..+300), 1h +119% (need <= +3500)"
margin_diff: -40.17
margin_diff_pct: -80.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.449
max_drawdown_pct: -4.558
chg_30m_pct: 52.517
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.452
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0662 BROK

Coin: [[BROK-d8012340]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +9.83% (need +50..+300), 1h +119% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +9.83% (need +50..+300), 1h +119% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 9.26 (need >=0.82)
- [[Rule F3]] PASS: liq $64,617 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 1645/707=2.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/?%, LP locked 100% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 62.449%, max drawdown -4.558%, 30m change 52.517%, first touch TP, hypothetical exit TP 26.452% → WIN
