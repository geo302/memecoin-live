---
near_miss: "NM-5082"
symbol: "Reflecto"
contract: "0xA69B6a615867c81D21f5dBBd3358D27425411Ba3"
detected_at: "2026-12-26T09:34:46-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.68 (need >=0.82)"
margin_diff: -0.138
margin_diff_pct: -16.83
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 116.334
max_drawdown_pct: -68.277
chg_30m_pct: -63.471
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 93.734
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5082 Reflecto

Coin: [[Reflecto-a69b1ba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.68 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +262% (need +50..+300), 1h +262% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.68 (need >=0.82)
- [[Rule F3]] PASS: liq $35,100 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 109/40=2.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 116.334%, max drawdown -68.277%, 30m change -63.471%, first touch TP, hypothetical exit TP 93.734% → WIN
