---
near_miss: "NM-0511"
symbol: "BITCOIN"
contract: "0xb69c50985240681235CE8b6C7Bba86b854220c06"
detected_at: "2026-12-12T17:35:44-05:00"
failed_check: "F1"
failed_detail: "5m +469% (need +50..+300), 1h +469% (need <= +3500)"
margin_diff: 169.0
margin_diff_pct: 56.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.126
max_drawdown_pct: 0.0
chg_30m_pct: 8.938
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 6.781
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0511 BITCOIN

Coin: [[BITCOIN-b69c0c06]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +469% (need +50..+300), 1h +469% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +469% (need +50..+300), 1h +469% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $22,791 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 57/28=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.97 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.126%, max drawdown 0.0%, 30m change 8.938%, first touch neither, hypothetical exit TIME_30M 6.781% → WIN
