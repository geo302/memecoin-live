---
near_miss: "NM-0505"
symbol: "CYBERCAT"
contract: "0x556a8C35F2A966BCA6d90Ee1191FB271A4298eFC"
detected_at: "2026-12-12T16:25:22-05:00"
failed_check: "F1"
failed_detail: "5m +515% (need +50..+300), 1h +515% (need <= +3500)"
margin_diff: 215.0
margin_diff_pct: 71.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.546
chg_30m_pct: -0.622
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.337
hypothetical_outcome: "LOSS"
smart_wallet_count: 21
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0505 CYBERCAT

Coin: [[CYBERCAT-556a8efc]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +515% (need +50..+300), 1h +515% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +515% (need +50..+300), 1h +515% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $23,581 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/28=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.93 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.546%, 30m change -0.622%, first touch SL, hypothetical exit STOP -11.337% → LOSS
