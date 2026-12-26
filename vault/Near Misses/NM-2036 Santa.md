---
near_miss: "NM-2036"
symbol: "Santa"
contract: "0xE3BDDB62aa1468AEF4D9318bdC4c69541Bc260bd"
detected_at: "2026-12-18T23:45:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 114/72=1.58 (need >=2)"
margin_diff: -0.417
margin_diff_pct: -20.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.253
max_drawdown_pct: -21.053
chg_30m_pct: -21.053
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.616
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2036 Santa

Coin: [[Santa-e3bd60bd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 114/72=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +623% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.66 (need >=0.82)
- [[Rule F3]] PASS: liq $27,277 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 114/72=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.83 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.253%, max drawdown -21.053%, 30m change -21.053%, first touch SL, hypothetical exit STOP -22.616% → LOSS
