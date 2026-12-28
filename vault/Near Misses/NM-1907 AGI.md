---
near_miss: "NM-1907"
symbol: "AGI"
contract: "0xb6dF18fC38Ed41b1D8005f303cED9A09aBE95D52"
detected_at: "2026-12-18T16:52:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/73=1.19 (need >=2)"
margin_diff: -0.808
margin_diff_pct: -40.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.933
max_drawdown_pct: 0.0
chg_30m_pct: 9.933
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.756
hypothetical_outcome: "WIN"
smart_wallet_count: 36
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1907 AGI

Coin: [[AGI-b6df5d52]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/73=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $40,234 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/73=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.933%, max drawdown 0.0%, 30m change 9.933%, first touch neither, hypothetical exit F6_TIME 7.756% → WIN
