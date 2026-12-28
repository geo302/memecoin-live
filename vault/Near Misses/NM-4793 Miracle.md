---
near_miss: "NM-4793"
symbol: "Miracle"
contract: "0x640889865769beE3d5f8a9cD28dCCc7318596410"
detected_at: "2026-12-25T17:40:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/74=1.05 (need >=2)"
margin_diff: -0.946
margin_diff_pct: -47.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.283
max_drawdown_pct: 0.0
chg_30m_pct: 32.283
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.663
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4793 Miracle

Coin: [[Miracle-64086410]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/74=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $40,487 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/74=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.283%, max drawdown 0.0%, 30m change 32.283%, first touch TP, hypothetical exit TP 29.663% → WIN
