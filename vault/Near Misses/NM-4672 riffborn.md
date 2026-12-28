---
near_miss: "NM-4672"
symbol: "riffborn"
contract: "0x4437bf37EF7F6aa655184C5B2c07C569e9593dce"
detected_at: "2026-12-25T08:59:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/60=1.22 (need >=2)"
margin_diff: -0.783
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.11
max_drawdown_pct: 0.0
chg_30m_pct: 9.11
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.949
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4672 riffborn

Coin: [[riffborn-44373dce]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/60=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $42,618 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/60=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.11%, max drawdown 0.0%, 30m change 9.11%, first touch neither, hypothetical exit F6_TIME 6.949% → WIN
