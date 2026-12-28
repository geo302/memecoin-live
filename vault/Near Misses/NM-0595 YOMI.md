---
near_miss: "NM-0595"
symbol: "YOMI"
contract: "0x6Aa0a96c19E1dA055D3D66394C10edD6EEcb8096"
detected_at: "2026-12-13T06:52:14-05:00"
failed_check: "F1"
failed_detail: "5m +515% (need +50..+300), 1h +515% (need <= +3500)"
margin_diff: 215.0
margin_diff_pct: 71.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.468
max_drawdown_pct: -0.146
chg_30m_pct: 11.378
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.173
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0595 YOMI

Coin: [[YOMI-6aa08096]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +515% (need +50..+300), 1h +515% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +515% (need +50..+300), 1h +515% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $23,774 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/27=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.468%, max drawdown -0.146%, 30m change 11.378%, first touch neither, hypothetical exit TIME_30M 9.173% → WIN
