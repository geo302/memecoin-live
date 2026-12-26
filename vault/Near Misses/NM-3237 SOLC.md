---
near_miss: "NM-3237"
symbol: "SOLC"
contract: "0x54F0388aC547F934D1a26B78308f3e39F6e5b4aE"
detected_at: "2026-12-21T18:21:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/49=1.41 (need >=2)"
margin_diff: -0.592
margin_diff_pct: -29.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.624
max_drawdown_pct: 0.0
chg_30m_pct: 44.624
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.76
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3237 SOLC

Coin: [[SOLC-54f0b4ae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/49=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $35,627 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/49=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.624%, max drawdown 0.0%, 30m change 44.624%, first touch TP, hypothetical exit TP 41.76% → WIN
