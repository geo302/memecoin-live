---
near_miss: "NM-0527"
symbol: "crack"
contract: "0xE635d41ed47BE11E8c08a045839b41E8943a1b5f"
detected_at: "2026-12-12T19:55:09-05:00"
failed_check: "F1"
failed_detail: "5m +439% (need +50..+300), 1h +439% (need <= +3500)"
margin_diff: 139.0
margin_diff_pct: 46.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.113
max_drawdown_pct: 0.0
chg_30m_pct: 17.324
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.001
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0527 crack

Coin: [[crack-e6351b5f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +439% (need +50..+300), 1h +439% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +439% (need +50..+300), 1h +439% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $22,086 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 50/25=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.113%, max drawdown 0.0%, 30m change 17.324%, first touch neither, hypothetical exit TIME_30M 15.001% → WIN
