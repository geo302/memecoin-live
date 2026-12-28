---
near_miss: "NM-3862"
symbol: "Shoggoth"
contract: "0x9199CCD5A6f54ea7B2f21902340BCfad83986231"
detected_at: "2026-12-23T09:21:38-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.45 (need >=0.82)"
margin_diff: -0.372
margin_diff_pct: -45.37
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 103.565
max_drawdown_pct: 0.0
chg_30m_pct: 103.565
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.485
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3862 Shoggoth

Coin: [[Shoggoth-91996231]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.45 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+300), 1h +108% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.45 (need >=0.82)
- [[Rule F3]] PASS: liq $32,691 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 36/18=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 103.565%, max drawdown 0.0%, 30m change 103.565%, first touch TP, hypothetical exit TP 21.485% → WIN
