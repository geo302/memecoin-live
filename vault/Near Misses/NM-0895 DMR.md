---
near_miss: "NM-0895"
symbol: "DMR"
contract: "0xf41DfFbcbEfe8D314814e68138D2886adb2C8592"
detected_at: "2026-12-15T19:36:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/59=1.20 (need >=2)"
margin_diff: -0.797
margin_diff_pct: -39.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.643
max_drawdown_pct: -7.054
chg_30m_pct: 13.643
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.393
hypothetical_outcome: "WIN"
smart_wallet_count: 34
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0895 DMR

Coin: [[DMR-f41d8592]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/59=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $32,866 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/59=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.643%, max drawdown -7.054%, 30m change 13.643%, first touch neither, hypothetical exit TIME_30M 11.393% → WIN
