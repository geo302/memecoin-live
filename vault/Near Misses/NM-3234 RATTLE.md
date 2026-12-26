---
near_miss: "NM-3234"
symbol: "RATTLE"
contract: "0x07ADeA84fb491B83eCE9898D067Af83376938b07"
detected_at: "2026-12-21T18:09:10-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.47 (need >=0.82)"
margin_diff: -0.348
margin_diff_pct: -42.44
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 340.49
max_drawdown_pct: 0.0
chg_30m_pct: 289.522
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 71.395
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3234 RATTLE

Coin: [[RATTLE-07ad8b07]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.47 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +135% (need +50..+300), 1h +135% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.47 (need >=0.82)
- [[Rule F3]] PASS: liq $30,804 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 78/30=2.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.67 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 340.49%, max drawdown 0.0%, 30m change 289.522%, first touch TP, hypothetical exit TP 71.395% → WIN
