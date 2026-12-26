---
near_miss: "NM-4150"
symbol: "curveball"
contract: "0x2b2680B1b9772710CBacFEc1fEDacd3075973783"
detected_at: "2026-12-24T02:56:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/47=1.36 (need >=2)"
margin_diff: -0.638
margin_diff_pct: -31.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.375
max_drawdown_pct: 0.0
chg_30m_pct: 47.375
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.457
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4150 curveball

Coin: [[curveball-2b263783]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/47=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $38,871 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/47=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.375%, max drawdown 0.0%, 30m change 47.375%, first touch TP, hypothetical exit TP 44.457% → WIN
