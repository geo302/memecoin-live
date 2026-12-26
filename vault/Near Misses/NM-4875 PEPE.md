---
near_miss: "NM-4875"
symbol: "PEPE++"
contract: "0x8c0f15a32495a0dBa1cc4Cc3D7F2CebBf221741D"
detected_at: "2026-12-25T21:49:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/46=1.41 (need >=2)"
margin_diff: -0.587
margin_diff_pct: -29.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.698
max_drawdown_pct: 0.0
chg_30m_pct: 24.698
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.834
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4875 PEPE

Coin: [[PEPE-8c0f741d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/46=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,640 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/46=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.698%, max drawdown 0.0%, 30m change 24.698%, first touch TP, hypothetical exit TP 21.834% → WIN
