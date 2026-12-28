---
near_miss: "NM-2831"
symbol: "FROGBOY"
contract: "0x5102953BBefFBea83fDAC6B5f44Ed9D909b072D6"
detected_at: "2026-12-20T15:00:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/66=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.986
max_drawdown_pct: -10.019
chg_30m_pct: 5.986
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.801
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2831 FROGBOY

Coin: [[FROGBOY-510272d6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/66=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +172% (need +50..+300), 1h +172% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $38,533 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/66=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.986%, max drawdown -10.019%, 30m change 5.986%, first touch SL, hypothetical exit STOP -11.801% → LOSS
