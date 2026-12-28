---
near_miss: "NM-3517"
symbol: "Grinch"
contract: "0x723f32D2494d14Eda9B115f4e10424CE6a3cc463"
detected_at: "2026-12-22T11:03:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/56=1.05 (need >=2)"
margin_diff: -0.946
margin_diff_pct: -47.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.643
max_drawdown_pct: 0.0
chg_30m_pct: 19.949
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.878
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3517 Grinch

Coin: [[Grinch-723fc463]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/56=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +100% (need +50..+300), 1h +100% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $32,354 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/56=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.643%, max drawdown 0.0%, 30m change 19.949%, first touch TP, hypothetical exit TP 36.878% → WIN
