---
near_miss: "NM-3545"
symbol: "Qavvi"
contract: "0x2ff1C0ed461D41Cd8BDA26c4271B77E3433009Ee"
detected_at: "2026-12-22T13:13:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/56=1.32 (need >=2)"
margin_diff: -0.679
margin_diff_pct: -33.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.981
max_drawdown_pct: 0.0
chg_30m_pct: 22.981
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.546
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3545 Qavvi

Coin: [[Qavvi-2ff109ee]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/56=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $37,613 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/56=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.62 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.981%, max drawdown 0.0%, 30m change 22.981%, first touch TP, hypothetical exit TP 20.546% → WIN
