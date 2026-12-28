---
near_miss: "NM-4111"
symbol: "LEAR"
contract: "0x4f7411c6D591527984556618bc99663f0f1B4f5A"
detected_at: "2026-12-24T00:43:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/62=1.26 (need >=2)"
margin_diff: -0.742
margin_diff_pct: -37.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.825
max_drawdown_pct: 0.0
chg_30m_pct: 3.825
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.769
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4111 LEAR

Coin: [[LEAR-4f744f5a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/62=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +276% (need +50..+300), 1h +276% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $44,806 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/62=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.825%, max drawdown 0.0%, 30m change 3.825%, first touch neither, hypothetical exit F6_TIME 1.769% → WIN
