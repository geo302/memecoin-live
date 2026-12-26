---
near_miss: "NM-4391"
symbol: "SSI"
contract: "0x751b9211c8338958a5a0C39a80256b8c08FD7150"
detected_at: "2026-12-24T16:33:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/44=1.43 (need >=2)"
margin_diff: -0.568
margin_diff_pct: -28.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.392
max_drawdown_pct: 0.0
chg_30m_pct: 2.217
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.193
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4391 SSI

Coin: [[SSI-751b7150]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/44=1.43 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $39,944 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/44=1.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.392%, max drawdown 0.0%, 30m change 2.217%, first touch neither, hypothetical exit F6_TIME 0.193% → WIN
