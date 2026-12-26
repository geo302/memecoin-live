---
near_miss: "NM-1956"
symbol: "TRD"
contract: "0xA5f7Ea2599dee72C4d9824fD1d24AA51a968a303"
detected_at: "2026-12-18T19:29:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/51=1.25 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.729
max_drawdown_pct: 0.0
chg_30m_pct: 34.729
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.061
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1956 TRD

Coin: [[TRD-a5f7a303]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/51=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,508 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/51=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.729%, max drawdown 0.0%, 30m change 34.729%, first touch TP, hypothetical exit TP 32.061% → WIN
