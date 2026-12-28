---
near_miss: "NM-1779"
symbol: "PUTIN"
contract: "0xA832321e66039274f03E662E299039E0A539B14E"
detected_at: "2026-12-18T10:23:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 97/61=1.59 (need >=2)"
margin_diff: -0.41
margin_diff_pct: -20.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.629
chg_30m_pct: -2.629
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.557
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1779 PUTIN

Coin: [[PUTIN-a832b14e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 97/61=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +635% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.70 (need >=0.82)
- [[Rule F3]] PASS: liq $25,950 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 97/61=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.88 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.629%, 30m change -2.629%, first touch neither, hypothetical exit F6_TIME -4.557% → LOSS
