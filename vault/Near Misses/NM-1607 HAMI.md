---
near_miss: "NM-1607"
symbol: "HAMI"
contract: "0xd8432697d163871cC06c565e409533673ae5255d"
detected_at: "2026-12-17T22:11:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/79=1.06 (need >=2)"
margin_diff: -0.937
margin_diff_pct: -46.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.698
max_drawdown_pct: 0.0
chg_30m_pct: 6.698
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.585
hypothetical_outcome: "WIN"
smart_wallet_count: 10
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1607 HAMI

Coin: [[HAMI-d843255d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/79=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $35,885 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/79=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.698%, max drawdown 0.0%, 30m change 6.698%, first touch neither, hypothetical exit F6_TIME 4.585% → WIN
