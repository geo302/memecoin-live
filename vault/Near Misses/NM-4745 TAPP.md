---
near_miss: "NM-4745"
symbol: "TAPP"
contract: "0x2a95951082CBe2f33F4e1e2B4E27e41609549874"
detected_at: "2026-12-25T14:34:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/57=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 29.052
max_drawdown_pct: -13.945
chg_30m_pct: 29.052
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -15.649
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4745 TAPP

Coin: [[TAPP-2a959874]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/57=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +176% (need +50..+300), 1h +176% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $39,383 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/57=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 29.052%, max drawdown -13.945%, 30m change 29.052%, first touch SL, hypothetical exit STOP -15.649% → LOSS
