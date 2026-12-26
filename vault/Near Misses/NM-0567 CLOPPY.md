---
near_miss: "NM-0567"
symbol: "CLOPPY"
contract: "0x739367748673742e8d928C9e44C45C8fbb218137"
detected_at: "2026-12-13T02:05:34-05:00"
failed_check: "F1"
failed_detail: "5m +526% (need +50..+300), 1h +526% (need <= +3500)"
margin_diff: 226.0
margin_diff_pct: 75.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.026
max_drawdown_pct: 0.0
chg_30m_pct: 4.946
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.868
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0567 CLOPPY

Coin: [[CLOPPY-73938137]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +526% (need +50..+300), 1h +526% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +526% (need +50..+300), 1h +526% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $24,172 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/32=2.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.026%, max drawdown 0.0%, 30m change 4.946%, first touch neither, hypothetical exit F6_TIME 2.868% → WIN
