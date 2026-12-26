---
near_miss: "NM-3524"
symbol: "Grinch"
contract: "0x78F4bbd96E5aedf9F7c4803D12654F4b3DC5adda"
detected_at: "2026-12-22T11:47:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/69=1.22 (need >=2)"
margin_diff: -0.783
margin_diff_pct: -39.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -3.313
chg_30m_pct: -3.313
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.228
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3524 Grinch

Coin: [[Grinch-78f4adda]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/69=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +260% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $41,995 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/69=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -3.313%, 30m change -3.313%, first touch neither, hypothetical exit F6_TIME -5.228% → LOSS
