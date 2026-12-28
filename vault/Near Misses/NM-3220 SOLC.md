---
near_miss: "NM-3220"
symbol: "SOLC"
contract: "0x2C743BE32b52EB5dD3EB3B087a2C43e9Bc230cED"
detected_at: "2026-12-21T16:59:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/48=1.31 (need >=2)"
margin_diff: -0.688
margin_diff_pct: -34.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.564
max_drawdown_pct: -4.727
chg_30m_pct: 18.095
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.9
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3220 SOLC

Coin: [[SOLC-2c740ced]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/48=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,692 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/48=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.564%, max drawdown -4.727%, 30m change 18.095%, first touch TP, hypothetical exit TP 31.9% → WIN
