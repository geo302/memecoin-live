---
near_miss: "NM-0545"
symbol: "AMM"
contract: "0x750445FB1b1010dDf0DEA5412EC17e63793081be"
detected_at: "2026-12-12T22:23:21-05:00"
failed_check: "F1"
failed_detail: "5m +442% (need +50..+300), 1h +442% (need <= +3500)"
margin_diff: 142.0
margin_diff_pct: 47.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 19.952
max_drawdown_pct: -6.936
chg_30m_pct: 2.625
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: 0.593
hypothetical_outcome: "WIN"
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0545 AMM

Coin: [[AMM-750481be]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +442% (need +50..+300), 1h +442% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +442% (need +50..+300), 1h +442% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $22,271 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/27=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 19.952%, max drawdown -6.936%, 30m change 2.625%, first touch neither, hypothetical exit BREAKEVEN 0.593% → WIN
