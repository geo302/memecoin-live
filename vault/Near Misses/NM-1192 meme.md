---
near_miss: "NM-1192"
symbol: "meme"
contract: "0x60DADC7461e97378ED00369036df8878a7Be7312"
detected_at: "2026-12-16T19:10:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/75=1.21 (need >=2)"
margin_diff: -0.787
margin_diff_pct: -39.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.603
chg_30m_pct: -0.769
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.734
hypothetical_outcome: "LOSS"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1192 meme

Coin: [[meme-60da7312]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/75=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +206% (need +50..+300), 1h +206% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $35,715 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/75=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.603%, 30m change -0.769%, first touch neither, hypothetical exit F6_TIME -2.734% → LOSS
