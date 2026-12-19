---
near_miss: "NM-2044"
symbol: "Santa"
contract: "0x63A5c8942D412fDb530e5CFac7A3e696b33d82c0"
detected_at: "2026-12-19T00:07:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/51=1.27 (need >=2)"
margin_diff: -0.725
margin_diff_pct: -36.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.174
max_drawdown_pct: 0.0
chg_30m_pct: 33.038
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 30.537
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2044 Santa

Coin: [[Santa-63a582c0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/51=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $37,084 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/51=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.174%, max drawdown 0.0%, 30m change 33.038%, first touch TP, hypothetical exit TP 30.537% → WIN
