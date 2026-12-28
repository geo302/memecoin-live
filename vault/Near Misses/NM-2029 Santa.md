---
near_miss: "NM-2029"
symbol: "Santa"
contract: "0xDF1bFcca81a436F071BE0463a681E4E41EA510eb"
detected_at: "2026-12-18T23:27:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/69=1.04 (need >=2)"
margin_diff: -0.957
margin_diff_pct: -47.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.616
max_drawdown_pct: 0.0
chg_30m_pct: 3.616
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.564
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2029 Santa

Coin: [[Santa-df1b10eb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/69=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $35,628 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/69=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.616%, max drawdown 0.0%, 30m change 3.616%, first touch neither, hypothetical exit F6_TIME 1.564% → WIN
