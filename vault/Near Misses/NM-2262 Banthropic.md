---
near_miss: "NM-2262"
symbol: "Banthropic"
contract: "0x8d86c0241ed637D956a9AEE16dbB93d12959D21E"
detected_at: "2026-12-19T09:57:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 118/76=1.55 (need >=2)"
margin_diff: -0.447
margin_diff_pct: -22.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.579
max_drawdown_pct: 0.0
chg_30m_pct: 14.579
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.311
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2262 Banthropic

Coin: [[Banthropic-8d86d21e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 118/76=1.55 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +874% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.69 (need >=0.82)
- [[Rule F3]] PASS: liq $31,691 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 118/76=1.55 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.579%, max drawdown 0.0%, 30m change 14.579%, first touch neither, hypothetical exit TIME_30M 12.311% → WIN
