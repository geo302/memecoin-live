---
near_miss: "NM-0857"
symbol: "YOLKO"
contract: "0xEE11CD2B5e41b3ECDf9E507Fb8E495236C9819d9"
detected_at: "2026-12-15T16:33:17-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.34 (need >=0.82)"
margin_diff: -0.478
margin_diff_pct: -58.29
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.473
max_drawdown_pct: -46.909
chg_30m_pct: -46.027
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.303
hypothetical_outcome: "LOSS"
smart_wallet_count: 46
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0857 YOLKO

Coin: [[YOLKO-ee1119d9]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.34 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.34 (need >=0.82)
- [[Rule F3]] PASS: liq $39,341 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/13=6.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 19.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 33.5%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 9.473%, max drawdown -46.909%, 30m change -46.027%, first touch SL, hypothetical exit STOP -14.303% → LOSS
