---
near_miss: "NM-3324"
symbol: "orion"
contract: "0xc82bf256D8279A6a464c5E0c2fcC3C964f314b07"
detected_at: "2026-12-21T23:38:44-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.28 (need >=0.82)"
margin_diff: -0.54
margin_diff_pct: -65.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 233.584
max_drawdown_pct: -0.05
chg_30m_pct: 223.544
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.508
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3324 orion

Coin: [[orion-c82b4b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.28 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.28 (need >=0.82)
- [[Rule F3]] PASS: liq $34,836 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 35/7=5.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 233.584%, max drawdown -0.05%, 30m change 223.544%, first touch TP, hypothetical exit TP 51.508% → WIN
