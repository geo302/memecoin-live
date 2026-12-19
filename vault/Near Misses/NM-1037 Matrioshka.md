---
near_miss: "NM-1037"
symbol: "Matrioshka"
contract: "0xD5b7C2f036FeeeB7da2bd9ca71dC9cf7E6f5635E"
detected_at: "2026-12-16T06:22:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/72=1.08 (need >=2)"
margin_diff: -0.917
margin_diff_pct: -45.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.338
max_drawdown_pct: 0.0
chg_30m_pct: 14.338
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.074
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1037 Matrioshka

Coin: [[Matrioshka-d5b7635e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/72=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $33,533 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/72=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.338%, max drawdown 0.0%, 30m change 14.338%, first touch neither, hypothetical exit TIME_30M 12.074% → WIN
