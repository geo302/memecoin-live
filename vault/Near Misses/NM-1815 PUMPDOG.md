---
near_miss: "NM-1815"
symbol: "PUMPDOG"
contract: "0x1726615b35c2f73Cce22D50aEBE222FBAd2e54a1"
detected_at: "2026-12-18T12:29:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/70=1.19 (need >=2)"
margin_diff: -0.814
margin_diff_pct: -40.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.629
max_drawdown_pct: 0.0
chg_30m_pct: 22.629
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.201
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1815 PUMPDOG

Coin: [[PUMPDOG-172654a1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/70=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +207% (need +50..+300), 1h +207% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $39,204 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/70=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.629%, max drawdown 0.0%, 30m change 22.629%, first touch TP, hypothetical exit TP 20.201% → WIN
