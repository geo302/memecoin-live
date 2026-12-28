---
near_miss: "NM-3893"
symbol: "GAY"
contract: "0x3fbb8cc9f27e14f89fd9abeC151fb504A30Bd53B"
detected_at: "2026-12-23T11:13:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/64=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.872
max_drawdown_pct: 0.0
chg_30m_pct: 42.245
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.964
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3893 GAY

Coin: [[GAY-3fbbd53b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/64=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $32,451 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/64=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.872%, max drawdown 0.0%, 30m change 42.245%, first touch TP, hypothetical exit TP 43.964% → WIN
