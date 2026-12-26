---
near_miss: "NM-0512"
symbol: "Unplug"
contract: "0xDFBB3A04234E52F2604Fce3cDE40F0E7C5Db6129"
detected_at: "2026-12-12T17:46:26-05:00"
failed_check: "F1"
failed_detail: "5m +397% (need +50..+300), 1h +397% (need <= +3500)"
margin_diff: 97.0
margin_diff_pct: 32.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.849
max_drawdown_pct: 0.0
chg_30m_pct: 28.733
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.298
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0512 Unplug

Coin: [[Unplug-dfbb6129]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +397% (need +50..+300), 1h +397% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +397% (need +50..+300), 1h +397% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $21,296 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 47/22=2.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.849%, max drawdown 0.0%, 30m change 28.733%, first touch TP, hypothetical exit TP 26.298% → WIN
