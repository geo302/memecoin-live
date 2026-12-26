---
near_miss: "NM-3939"
symbol: "DREAM"
contract: "0xad2f8e1D91aC04819591cF1cE46AAfC60C017Dcb"
detected_at: "2026-12-23T14:13:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/68=1.09 (need >=2)"
margin_diff: -0.912
margin_diff_pct: -45.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.268
max_drawdown_pct: 0.0
chg_30m_pct: 40.268
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.49
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3939 DREAM

Coin: [[DREAM-ad2f7dcb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/68=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $36,904 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/68=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.268%, max drawdown 0.0%, 30m change 40.268%, first touch TP, hypothetical exit TP 37.49% → WIN
