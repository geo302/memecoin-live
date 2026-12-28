---
near_miss: "NM-3454"
symbol: "FABLET"
contract: "0x8605779792edAE095E7bd1Cda3987c3f209BCccc"
detected_at: "2026-12-22T06:58:11-05:00"
failed_check: "F1"
failed_detail: "5m +10.23% (need +50..+300), 1h +247% (need <= +3500)"
margin_diff: -39.77
margin_diff_pct: -79.54
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 126.142
max_drawdown_pct: -5.384
chg_30m_pct: 94.207
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.889
hypothetical_outcome: "WIN"
smart_wallet_count: 38
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3454 FABLET

Coin: [[FABLET-8605cccc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +10.23% (need +50..+300), 1h +247% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +10.23% (need +50..+300), 1h +247% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.90 (need >=0.82)
- [[Rule F3]] PASS: liq $25,387 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 411/195=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 14.5%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 126.142%, max drawdown -5.384%, 30m change 94.207%, first touch TP, hypothetical exit TP 32.889% → WIN
