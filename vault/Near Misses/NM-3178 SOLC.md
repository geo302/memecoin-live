---
near_miss: "NM-3178"
symbol: "SOLC"
contract: "0x994eCaDa38B95Ee50956606e98C729dA24C6966D"
detected_at: "2026-12-21T14:12:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/56=1.27 (need >=2)"
margin_diff: -0.732
margin_diff_pct: -36.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.718
max_drawdown_pct: 0.0
chg_30m_pct: 42.249
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.813
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3178 SOLC

Coin: [[SOLC-994e966d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/56=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +143% (need +50..+300), 1h +143% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,712 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/56=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.718%, max drawdown 0.0%, 30m change 42.249%, first touch TP, hypothetical exit TP 43.813% → WIN
