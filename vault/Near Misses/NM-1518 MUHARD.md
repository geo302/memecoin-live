---
near_miss: "NM-1518"
symbol: "MUHARD"
contract: "0xBE1f3f80e25C3A0a85Dd457672D938ee4F00aDf7"
detected_at: "2026-12-17T16:25:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/51=1.65 (need >=2)"
margin_diff: -0.353
margin_diff_pct: -17.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.599
max_drawdown_pct: -12.7
chg_30m_pct: 1.599
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.429
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1518 MUHARD

Coin: [[MUHARD-be1fadf7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/51=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +257% (need +50..+300), 1h +577% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.40 (need >=0.82)
- [[Rule F3]] PASS: liq $25,171 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/51=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.69 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 1.599%, max drawdown -12.7%, 30m change 1.599%, first touch SL, hypothetical exit STOP -14.429% → LOSS
