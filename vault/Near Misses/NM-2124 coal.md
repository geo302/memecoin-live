---
near_miss: "NM-2124"
symbol: "coal"
contract: "0xF50a1aa7298c0446957Bc26Cb74AE814E3b293Be"
detected_at: "2026-12-19T03:43:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/77=1.16 (need >=2)"
margin_diff: -0.844
margin_diff_pct: -42.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -15.298
chg_30m_pct: -12.577
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -16.975
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2124 coal

Coin: [[coal-f50a93be]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/77=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +228% (need +50..+300), 1h +228% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $42,985 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/77=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -15.298%, 30m change -12.577%, first touch SL, hypothetical exit STOP -16.975% → LOSS
