---
near_miss: "NM-1952"
symbol: "TRD"
contract: "0xbb5deFd50cCe61Ef23e0177D719dEEd9342E7287"
detected_at: "2026-12-18T19:17:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/70=1.06 (need >=2)"
margin_diff: -0.943
margin_diff_pct: -47.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.052
max_drawdown_pct: 0.0
chg_30m_pct: 6.052
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.952
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1952 TRD

Coin: [[TRD-bb5d7287]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/70=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $36,510 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/70=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.052%, max drawdown 0.0%, 30m change 6.052%, first touch neither, hypothetical exit F6_TIME 3.952% → WIN
