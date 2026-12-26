---
near_miss: "NM-4099"
symbol: "TEC"
contract: "0xD3c9D181C652eD5279EAF8FDEc699d7e390DcDe1"
detected_at: "2026-12-24T00:03:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/60=1.35 (need >=2)"
margin_diff: -0.65
margin_diff_pct: -32.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -12.5
chg_30m_pct: -11.638
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.233
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4099 TEC

Coin: [[TEC-d3c9cde1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/60=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +263% (need +50..+300), 1h +263% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $43,888 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/60=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -12.5%, 30m change -11.638%, first touch SL, hypothetical exit STOP -14.233% → LOSS
