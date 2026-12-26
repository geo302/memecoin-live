---
near_miss: "NM-3475"
symbol: "Grinch"
contract: "0x23F0C79fF011F2d909b03F6107726D6C766aA422"
detected_at: "2026-12-22T08:19:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/67=1.30 (need >=2)"
margin_diff: -0.701
margin_diff_pct: -35.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.05
max_drawdown_pct: -8.445
chg_30m_pct: 0.05
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.932
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3475 Grinch

Coin: [[Grinch-23f0a422]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/67=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +266% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $42,207 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/67=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.05%, max drawdown -8.445%, 30m change 0.05%, first touch neither, hypothetical exit F6_TIME -1.932% → LOSS
