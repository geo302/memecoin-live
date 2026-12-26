---
near_miss: "NM-2590"
symbol: "RENTR"
contract: "0x731285533f3dFf544689b861611A1DD5cC01dAd6"
detected_at: "2026-12-20T03:03:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/56=1.16 (need >=2)"
margin_diff: -0.839
margin_diff_pct: -41.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.171
max_drawdown_pct: 0.0
chg_30m_pct: 42.779
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.336
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2590 RENTR

Coin: [[RENTR-7312dad6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/56=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +119% (need +50..+300), 1h +119% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $34,470 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/56=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.171%, max drawdown 0.0%, 30m change 42.779%, first touch TP, hypothetical exit TP 40.336% → WIN
