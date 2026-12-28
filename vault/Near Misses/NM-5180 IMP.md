---
near_miss: "NM-5180"
symbol: "IMP"
contract: "0x70b513Ffd20DFc8231f3F1Aa0f2E38035c2a5d4c"
detected_at: "2026-12-26T14:43:15-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.72 (need >=0.82)"
margin_diff: -0.099
margin_diff_pct: -12.07
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 46.356
max_drawdown_pct: 0.0
chg_30m_pct: 46.356
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 43.458
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-5180 IMP

Coin: [[IMP-70b55d4c]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.72 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.72 (need >=0.82)
- [[Rule F3]] PASS: liq $38,091 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 81/40=2.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 46.356%, max drawdown 0.0%, 30m change 46.356%, first touch TP, hypothetical exit TP 43.458% → WIN
