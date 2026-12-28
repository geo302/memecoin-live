---
near_miss: "NM-3027"
symbol: "MIRIN"
contract: "0x3F52D18D0EB6E6E806c00D0353F72D97a82768d4"
detected_at: "2026-12-21T04:40:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/73=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.194
max_drawdown_pct: 0.0
chg_30m_pct: 0.194
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.79
hypothetical_outcome: "LOSS"
smart_wallet_count: 14
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3027 MIRIN

Coin: [[MIRIN-3f5268d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/73=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $37,290 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/73=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.194%, max drawdown 0.0%, 30m change 0.194%, first touch neither, hypothetical exit F6_TIME -1.79% → LOSS
