---
near_miss: "NM-4652"
symbol: "HELP"
contract: "0xf8F222446986D48F62EeB2E8490237e3653E3C61"
detected_at: "2026-12-25T07:42:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.42 (need >=0.82)"
margin_diff: -0.395
margin_diff_pct: -48.17
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.492
max_drawdown_pct: 0.0
chg_30m_pct: 14.074
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.789
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-4652 HELP

Coin: [[HELP-f8f23c61]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.42 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +134% (need +50..+300), 1h +134% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.42 (need >=0.82)
- [[Rule F3]] PASS: liq $36,997 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/18=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.492%, max drawdown 0.0%, 30m change 14.074%, first touch TP, hypothetical exit TP 33.789% → WIN
