---
near_miss: "NM-2970"
symbol: "neuron"
contract: "0x0B0e5fBeA2f4A71599cC6A6dF42BCd9B8D685423"
detected_at: "2026-12-20T23:19:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/55=1.24 (need >=2)"
margin_diff: -0.764
margin_diff_pct: -38.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.764
max_drawdown_pct: 0.0
chg_30m_pct: 35.764
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.526
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2970 neuron

Coin: [[neuron-0b0e5423]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/55=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +179% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,782 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/55=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.764%, max drawdown 0.0%, 30m change 35.764%, first touch TP, hypothetical exit TP 19.526% → WIN
