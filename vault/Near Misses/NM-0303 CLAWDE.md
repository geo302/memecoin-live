---
near_miss: "NM-0303"
symbol: "CLAWDE"
contract: "0xAc94DB0a61f42dAA982C5D10197c79F216772B07"
detected_at: "2026-12-08T21:41:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 439/327=1.34 (need >=2)"
margin_diff: -0.657
margin_diff_pct: -32.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.402
max_drawdown_pct: -34.941
chg_30m_pct: 8.827
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -19.739
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0303 CLAWDE

Coin: [[CLAWDE-ac942b07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 439/327=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +51.7% (need +50..+300), 1h +466% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.77 (need >=0.82)
- [[Rule F3]] PASS: liq $54,008 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 439/327=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 10.402%, max drawdown -34.941%, 30m change 8.827%, first touch SL, hypothetical exit STOP -19.739% → LOSS
