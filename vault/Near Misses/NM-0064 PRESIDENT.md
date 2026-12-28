---
near_miss: "NM-0064"
symbol: "PRESIDENT"
contract: "0x7165A27B69cb0cEdD7A231AAC78a453659D5f845"
detected_at: "2026-11-28T19:00:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1332/935=1.42 (need >=2)"
margin_diff: -0.575
margin_diff_pct: -28.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 55.216
max_drawdown_pct: -13.699
chg_30m_pct: 32.982
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.408
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0064 PRESIDENT

Coin: [[PRESIDENT-7165f845]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1332/935=1.42 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.31% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 21.44 (need >=0.82)
- [[Rule F3]] PASS: liq $33,766 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1332/935=1.42 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 55.216%, max drawdown -13.699%, 30m change 32.982%, first touch SL, hypothetical exit STOP -15.408% → LOSS
