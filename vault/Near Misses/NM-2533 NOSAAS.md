---
near_miss: "NM-2533"
symbol: "NOSAAS"
contract: "0x83C772EA4bF452Ec61A9e3Acad4293e29BEaB2BC"
detected_at: "2026-12-20T00:15:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 147/118=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.968
max_drawdown_pct: 0.0
chg_30m_pct: 16.968
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.652
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2533 NOSAAS

Coin: [[NOSAAS-83c7b2bc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 147/118=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +128% (need +50..+300), 1h +783% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.04 (need >=0.82)
- [[Rule F3]] PASS: liq $29,829 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 147/118=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 16.968%, max drawdown 0.0%, 30m change 16.968%, first touch neither, hypothetical exit TIME_30M 14.652% → WIN
