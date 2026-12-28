---
near_miss: "NM-0607"
symbol: "FUCKOFF"
contract: "0x356d8B69a0a8b8516Aef51d0A678808259Ea46AD"
detected_at: "2026-12-13T08:24:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/44=1.84 (need >=2)"
margin_diff: -0.159
margin_diff_pct: -7.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.414
chg_30m_pct: -1.414
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.366
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0607 FUCKOFF

Coin: [[FUCKOFF-356d46ad]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/44=1.84 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +583% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.37 (need >=0.82)
- [[Rule F3]] PASS: liq $25,021 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/44=1.84 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.414%, 30m change -1.414%, first touch neither, hypothetical exit F6_TIME -3.366% → LOSS
