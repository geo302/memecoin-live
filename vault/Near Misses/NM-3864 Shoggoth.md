---
near_miss: "NM-3864"
symbol: "Shoggoth"
contract: "0xaC4D8C72478a0dD85B41A1caE324e9c0EAD422a8"
detected_at: "2026-12-23T09:29:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/66=1.11 (need >=2)"
margin_diff: -0.894
margin_diff_pct: -44.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.059
max_drawdown_pct: 0.0
chg_30m_pct: 9.721
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.548
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3864 Shoggoth

Coin: [[Shoggoth-ac4d22a8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/66=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,398 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/66=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.059%, max drawdown 0.0%, 30m change 9.721%, first touch neither, hypothetical exit F6_TIME 7.548% → WIN
