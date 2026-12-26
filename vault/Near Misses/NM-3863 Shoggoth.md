---
near_miss: "NM-3863"
symbol: "Shoggoth"
contract: "0x99C8a8f70B3f4E81CA39d0A5A070e3F1be22c413"
detected_at: "2026-12-23T09:26:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/71=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.507
max_drawdown_pct: -1.176
chg_30m_pct: -1.176
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.356
hypothetical_outcome: "LOSS"
smart_wallet_count: 39
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3863 Shoggoth

Coin: [[Shoggoth-99c8c413]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/71=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +230% (need +50..+300), 1h +230% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $41,099 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/71=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.507%, max drawdown -1.176%, 30m change -1.176%, first touch neither, hypothetical exit BREAKEVEN -0.356% → LOSS
