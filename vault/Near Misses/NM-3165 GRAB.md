---
near_miss: "NM-3165"
symbol: "GRAB"
contract: "0x4639478399a2003De1C138Ba35742645d1134d17"
detected_at: "2026-12-21T13:28:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/49=1.37 (need >=2)"
margin_diff: -0.633
margin_diff_pct: -31.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 38.759
max_drawdown_pct: 0.0
chg_30m_pct: 38.759
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.011
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3165 GRAB

Coin: [[GRAB-46394d17]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/49=1.37 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +141% (need +50..+300), 1h +141% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,932 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/49=1.37 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.57 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 38.759%, max drawdown 0.0%, 30m change 38.759%, first touch TP, hypothetical exit TP 36.011% → WIN
