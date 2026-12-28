---
near_miss: "NM-2712"
symbol: "KIN3TIQ"
contract: "0xC1696eFC4b157FD563277D53fEfc6E1c6147143F"
detected_at: "2026-12-20T09:45:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/81=1.15 (need >=2)"
margin_diff: -0.852
margin_diff_pct: -42.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.917
max_drawdown_pct: 0.0
chg_30m_pct: 6.917
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.8
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2712 KIN3TIQ

Coin: [[KIN3TIQ-c169143f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/81=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +248% (need +50..+300), 1h +248% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $42,858 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/81=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.917%, max drawdown 0.0%, 30m change 6.917%, first touch neither, hypothetical exit F6_TIME 4.8% → WIN
