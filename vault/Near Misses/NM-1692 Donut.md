---
near_miss: "NM-1692"
symbol: "Donut"
contract: "0x73A894A3377e985d368AC89bf852e0CE3FEA42A7"
detected_at: "2026-12-18T04:50:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/64=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.918
max_drawdown_pct: -11.556
chg_30m_pct: 16.398
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.307
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1692 Donut

Coin: [[Donut-73a842a7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/64=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,529 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/64=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.918%, max drawdown -11.556%, 30m change 16.398%, first touch SL, hypothetical exit STOP -13.307% → LOSS
