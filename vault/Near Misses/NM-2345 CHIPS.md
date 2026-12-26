---
near_miss: "NM-2345"
symbol: "CHIPS"
contract: "0xDFB4089525c2ead5102cc4E554333D0a391f3ef7"
detected_at: "2026-12-19T14:22:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 113/82=1.38 (need >=2)"
margin_diff: -0.622
margin_diff_pct: -31.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.172
max_drawdown_pct: 0.0
chg_30m_pct: 31.172
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.559
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2345 CHIPS

Coin: [[CHIPS-dfb43ef7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 113/82=1.38 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +789% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.77 (need >=0.82)
- [[Rule F3]] PASS: liq $30,041 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 113/82=1.38 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.172%, max drawdown 0.0%, 30m change 31.172%, first touch TP, hypothetical exit TP 22.559% → WIN
