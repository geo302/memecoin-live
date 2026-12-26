---
near_miss: "NM-2848"
symbol: "FROGBOY"
contract: "0x7E6445B283AB90eb2522C5f6146599dacF7E6922"
detected_at: "2026-12-20T15:36:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 135/106=1.27 (need >=2)"
margin_diff: -0.726
margin_diff_pct: -36.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.994
max_drawdown_pct: -2.813
chg_30m_pct: -2.813
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.737
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2848 FROGBOY

Coin: [[FROGBOY-7e646922]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 135/106=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +920% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.77 (need >=0.82)
- [[Rule F3]] PASS: liq $32,249 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 135/106=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.994%, max drawdown -2.813%, 30m change -2.813%, first touch neither, hypothetical exit F6_TIME -4.737% → LOSS
