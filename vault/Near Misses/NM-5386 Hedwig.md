---
near_miss: "NM-5386"
symbol: "Hedwig"
contract: "0x7C4a98C73231bF44435C1D8541b05E2EdcC99C20"
detected_at: "2026-12-27T03:22:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 162/127=1.28 (need >=2)"
margin_diff: -0.724
margin_diff_pct: -36.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.26
max_drawdown_pct: 0.0
chg_30m_pct: 47.26
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.604
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5386 Hedwig

Coin: [[Hedwig-7c4a9c20]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 162/127=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $38,560 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 162/127=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.26%, max drawdown 0.0%, 30m change 47.26%, first touch TP, hypothetical exit TP 39.604% → WIN
