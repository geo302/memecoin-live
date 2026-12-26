---
near_miss: "NM-4397"
symbol: "MYSANTA"
contract: "0xF7241CE99A92ab22d7b78E202AF47228A751B917"
detected_at: "2026-12-24T16:52:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 328/193=1.70 (need >=2)"
margin_diff: -0.301
margin_diff_pct: -15.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -38.961
chg_30m_pct: -15.461
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.513
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4397 MYSANTA

Coin: [[MYSANTA-f724b917]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 328/193=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +52.27% (need +50..+300), 1h +679% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.83 (need >=0.82)
- [[Rule F3]] PASS: liq $70,959 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 328/193=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -38.961%, 30m change -15.461%, first touch SL, hypothetical exit STOP -11.513% → LOSS
