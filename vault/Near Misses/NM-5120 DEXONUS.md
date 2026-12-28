---
near_miss: "NM-5120"
symbol: "DEXONUS"
contract: "0xfb81aed06d2acc0dc6fc441f8a368de917e60fa7"
detected_at: "2026-12-26T11:52:01-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.221
margin_diff_pct: -26.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.021
max_drawdown_pct: -21.805
chg_30m_pct: 43.021
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -23.353
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5120 DEXONUS

Coin: [[DEXONUS-fb810fa7]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +117.45% (need +50..+300), 1h +117.45% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $25,001 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/21=2.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.79 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.021%, max drawdown -21.805%, 30m change 43.021%, first touch SL, hypothetical exit STOP -23.353% → LOSS
