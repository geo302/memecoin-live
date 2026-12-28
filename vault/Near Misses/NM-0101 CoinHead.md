---
near_miss: "NM-0101"
symbol: "CoinHead"
contract: "0x8CD863a3a5f6A8eC5f903d79269e27F8A653Dd49"
detected_at: "2026-12-02T10:56:02-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.48 (need >=0.82)"
margin_diff: -0.337
margin_diff_pct: -41.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0101 CoinHead

Coin: [[CoinHead-8cd8dd49]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.48 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +118% (need +50..+150)
- [[Rule F2]] FAIL: vol1h/liq 0.48 (need >=0.82)
- [[Rule F3]] PASS: liq $32,527 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/6=4.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 18.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
