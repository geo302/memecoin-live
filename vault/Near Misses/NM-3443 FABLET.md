---
near_miss: "NM-3443"
symbol: "FABLET"
contract: "0x8605779792edAE095E7bd1Cda3987c3f209BCccc"
detected_at: "2026-12-22T06:24:12-05:00"
failed_check: "F1"
failed_detail: "5m +16.53% (need +50..+300), 1h +208% (need <= +3500)"
margin_diff: -33.47
margin_diff_pct: -66.94
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.267
max_drawdown_pct: 0.0
chg_30m_pct: 20.384
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.074
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-3443 FABLET

Coin: [[FABLET-8605cccc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +16.53% (need +50..+300), 1h +208% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +16.53% (need +50..+300), 1h +208% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $21,525 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 168/83=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 14.5%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 47.267%, max drawdown 0.0%, 30m change 20.384%, first touch TP, hypothetical exit TP 36.074% → WIN
