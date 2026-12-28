---
near_miss: "NM-5366"
symbol: "Hedwig"
contract: "0x5167f3E0e24f9B304466CA0396d2d0Fe38Cf7a8D"
detected_at: "2026-12-27T00:53:13-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.57 (need >=0.82)"
margin_diff: -0.249
margin_diff_pct: -30.37
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.888
max_drawdown_pct: 0.0
chg_30m_pct: 35.155
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.158
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5366 Hedwig

Coin: [[Hedwig-51677a8d]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.57 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +171% (need +50..+300), 1h +171% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.57 (need >=0.82)
- [[Rule F3]] PASS: liq $39,092 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 66/28=2.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.888%, max drawdown 0.0%, 30m change 35.155%, first touch TP, hypothetical exit TP 35.158% → WIN
