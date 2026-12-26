---
near_miss: "NM-5006"
symbol: "Freenet"
contract: "0x54629947Cb7A28767342c3EBb61519f016A74BE1"
detected_at: "2026-12-26T04:43:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/54=1.22 (need >=2)"
margin_diff: -0.778
margin_diff_pct: -38.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 87.453
max_drawdown_pct: 0.0
chg_30m_pct: 87.453
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 83.741
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5006 Freenet

Coin: [[Freenet-54624be1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/54=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +125% (need +50..+300), 1h +125% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $35,348 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/54=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 87.453%, max drawdown 0.0%, 30m change 87.453%, first touch TP, hypothetical exit TP 83.741% → WIN
