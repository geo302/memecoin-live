---
near_miss: "NM-5022"
symbol: "Freenet"
contract: "0x5ff240d3a02f9C19d49F2dF010e5c1929cC6BC09"
detected_at: "2026-12-26T05:39:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/64=1.34 (need >=2)"
margin_diff: -0.656
margin_diff_pct: -32.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 52.73
max_drawdown_pct: 0.0
chg_30m_pct: 44.368
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 27.351
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5022 Freenet

Coin: [[Freenet-5ff2bc09]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/64=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $36,938 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/64=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 52.73%, max drawdown 0.0%, 30m change 44.368%, first touch TP, hypothetical exit TP 27.351% → WIN
