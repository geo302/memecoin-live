---
near_miss: "NM-1201"
symbol: "BASEMINI"
contract: "0xb2DDD5E43Bd174c92bf4FF0d544f7B21831E376A"
detected_at: "2026-12-16T19:56:37-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.32 (need >=0.82)"
margin_diff: -0.5
margin_diff_pct: -60.98
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 395.634
max_drawdown_pct: 0.0
chg_30m_pct: 339.05
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.509
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-1201 BASEMINI

Coin: [[BASEMINI-b2dd376a]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.32 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.32 (need >=0.82)
- [[Rule F3]] PASS: liq $25,931 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 41/14=2.93 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 395.634%, max drawdown 0.0%, 30m change 339.05%, first touch TP, hypothetical exit TP 35.509% → WIN
