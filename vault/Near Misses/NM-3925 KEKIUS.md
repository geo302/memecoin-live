---
near_miss: "NM-3925"
symbol: "KEKIUS"
contract: "0x6F9B2DFDCb8bD52B120729575639532BC8f7c994"
detected_at: "2026-12-23T13:20:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/67=1.24 (need >=2)"
margin_diff: -0.761
margin_diff_pct: -38.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.489
max_drawdown_pct: 0.0
chg_30m_pct: 25.489
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.004
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3925 KEKIUS

Coin: [[KEKIUS-6f9bc994]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/67=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $40,928 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/67=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.489%, max drawdown 0.0%, 30m change 25.489%, first touch TP, hypothetical exit TP 23.004% → WIN
