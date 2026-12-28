---
near_miss: "NM-0894"
symbol: "WFRAX"
contract: "0xfa31ffC64F3dad3994b7978aF24354fe5B119B07"
detected_at: "2026-12-15T19:35:20-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.489
margin_diff_pct: -59.63
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 372.021
max_drawdown_pct: 0.0
chg_30m_pct: 310.554
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 57.417
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0894 WFRAX

Coin: [[WFRAX-fa319b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $29,908 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/22=3.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 372.021%, max drawdown 0.0%, 30m change 310.554%, first touch TP, hypothetical exit TP 57.417% → WIN
