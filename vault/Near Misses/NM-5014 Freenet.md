---
near_miss: "NM-5014"
symbol: "Freenet"
contract: "0x54E33CA1aC7e459fB1666De6bF75B92aE75ab086"
detected_at: "2026-12-26T05:13:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/53=1.45 (need >=2)"
margin_diff: -0.547
margin_diff_pct: -27.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 26.232
max_drawdown_pct: 0.0
chg_30m_pct: 26.232
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.732
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5014 Freenet

Coin: [[Freenet-54e3b086]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/53=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +253% (need +50..+300), 1h +253% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $44,139 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/53=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 26.232%, max drawdown 0.0%, 30m change 26.232%, first touch TP, hypothetical exit TP 23.732% → WIN
