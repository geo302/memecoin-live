---
near_miss: "NM-2985"
symbol: "OFFICENOUN"
contract: "0x5be22033549FE7a5A8699CE2956C8d0F364d500d"
detected_at: "2026-12-21T00:32:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/66=1.21 (need >=2)"
margin_diff: -0.788
margin_diff_pct: -39.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.394
max_drawdown_pct: 0.0
chg_30m_pct: 14.394
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.129
hypothetical_outcome: "WIN"
smart_wallet_count: 18
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2985 OFFICENOUN

Coin: [[OFFICENOUN-5be2500d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/66=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +202% (need +50..+300), 1h +202% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $39,370 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/66=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.394%, max drawdown 0.0%, 30m change 14.394%, first touch neither, hypothetical exit TIME_30M 12.129% → WIN
