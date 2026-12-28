---
near_miss: "NM-1247"
symbol: "POICHONK"
contract: "0xFad0E718081d7E778369D9f4f8bd2Fc32e80829F"
detected_at: "2026-12-16T23:30:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/66=1.24 (need >=2)"
margin_diff: -0.758
margin_diff_pct: -37.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.034
max_drawdown_pct: 0.0
chg_30m_pct: 4.162
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.099
hypothetical_outcome: "WIN"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1247 POICHONK

Coin: [[POICHONK-fad0829f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/66=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +225% (need +50..+300), 1h +225% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $37,868 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/66=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.034%, max drawdown 0.0%, 30m change 4.162%, first touch neither, hypothetical exit F6_TIME 2.099% → WIN
