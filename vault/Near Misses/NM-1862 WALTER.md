---
near_miss: "NM-1862"
symbol: "WALTER"
contract: "0xa6DDC52bE30F0D4dCdfb93f13912CdCF13d54E39"
detected_at: "2026-12-18T14:45:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/53=1.74 (need >=2)"
margin_diff: -0.264
margin_diff_pct: -13.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.444
max_drawdown_pct: 0.0
chg_30m_pct: 1.867
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.15
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1862 WALTER

Coin: [[WALTER-a6dd4e39]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/53=1.74 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +610% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.48 (need >=0.82)
- [[Rule F3]] PASS: liq $26,026 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/53=1.74 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.95 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.444%, max drawdown 0.0%, 30m change 1.867%, first touch neither, hypothetical exit F6_TIME -0.15% → LOSS
