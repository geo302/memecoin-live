---
near_miss: "NM-4067"
symbol: "LEAR"
contract: "0x1dd0A31b8B09A8591837c8B0FcE162CaE38f1bE0"
detected_at: "2026-12-23T22:25:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/62=1.13 (need >=2)"
margin_diff: -0.871
margin_diff_pct: -43.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.939
max_drawdown_pct: 0.0
chg_30m_pct: 10.939
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.743
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4067 LEAR

Coin: [[LEAR-1dd01be0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/62=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $38,592 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/62=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.939%, max drawdown 0.0%, 30m change 10.939%, first touch neither, hypothetical exit F6_TIME 8.743% → WIN
