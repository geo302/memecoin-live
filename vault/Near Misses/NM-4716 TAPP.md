---
near_miss: "NM-4716"
symbol: "TAPP"
contract: "0x7E32015b2Be7a2485699a37528143FE7a433f48f"
detected_at: "2026-12-25T11:50:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/56=1.23 (need >=2)"
margin_diff: -0.768
margin_diff_pct: -38.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.712
max_drawdown_pct: -7.211
chg_30m_pct: 15.712
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.42
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4716 TAPP

Coin: [[TAPP-7e32f48f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/56=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +254% (need +50..+300), 1h +254% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $44,538 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/56=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.712%, max drawdown -7.211%, 30m change 15.712%, first touch neither, hypothetical exit TIME_30M 13.42% → WIN
