---
near_miss: "NM-3790"
symbol: "CHIRPTO"
contract: "0x7348ec514a34FCc781882FaAfd969f6793DAf279"
detected_at: "2026-12-23T04:33:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/46=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.327
max_drawdown_pct: 0.0
chg_30m_pct: 36.327
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.628
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3790 CHIRPTO

Coin: [[CHIRPTO-7348f279]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/46=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,043 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/46=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.327%, max drawdown 0.0%, 30m change 36.327%, first touch TP, hypothetical exit TP 33.628% → WIN
