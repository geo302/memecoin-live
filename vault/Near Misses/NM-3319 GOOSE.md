---
near_miss: "NM-3319"
symbol: "GOOSE"
contract: "0x605896B35CaD4a115862f47E1d9289D758a6BB07"
detected_at: "2026-12-21T23:26:35-05:00"
failed_check: "F1"
failed_detail: "5m +45.27% (need +50..+300), 1h +939% (need <= +3500)"
margin_diff: -4.73
margin_diff_pct: -9.46
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -32.468
chg_30m_pct: -13.354
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -30.021
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-3319 GOOSE

Coin: [[GOOSE-6058bb07]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +45.27% (need +50..+300), 1h +939% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +45.27% (need +50..+300), 1h +939% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.05 (need >=0.82)
- [[Rule F3]] PASS: liq $82,467 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 423/211=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -32.468%, 30m change -13.354%, first touch SL, hypothetical exit STOP -30.021% → LOSS
