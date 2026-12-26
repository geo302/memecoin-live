---
near_miss: "NM-3642"
symbol: "QTC"
contract: "0x8BC90be9a2cbd4AE731EED19E260e975cDD26991"
detected_at: "2026-12-22T19:30:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/86=0.97 (need >=2)"
margin_diff: -1.035
margin_diff_pct: -51.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.496
max_drawdown_pct: 0.0
chg_30m_pct: 18.496
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.149
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3642 QTC

Coin: [[QTC-8bc96991]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/86=0.97 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +155% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.30 (need >=0.82)
- [[Rule F3]] PASS: liq $36,892 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/86=0.97 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.496%, max drawdown 0.0%, 30m change 18.496%, first touch neither, hypothetical exit TIME_30M 16.149% → WIN
