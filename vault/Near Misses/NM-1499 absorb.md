---
near_miss: "NM-1499"
symbol: "absorb"
contract: "0x2A10EC0a250598A6165a393c5EaeaBe3c3A46020"
detected_at: "2026-12-17T15:27:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 90/57=1.58 (need >=2)"
margin_diff: -0.421
margin_diff_pct: -21.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.182
max_drawdown_pct: 0.0
chg_30m_pct: 1.182
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.822
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1499 absorb

Coin: [[absorb-2a106020]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 90/57=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +599% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.43 (need >=0.82)
- [[Rule F3]] PASS: liq $25,735 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 90/57=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.182%, max drawdown 0.0%, 30m change 1.182%, first touch neither, hypothetical exit F6_TIME -0.822% → LOSS
