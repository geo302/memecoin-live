---
near_miss: "NM-2487"
symbol: "LOLCOIN"
contract: "0x350c4EE229978e449cbD3e80ED15168C934dec10"
detected_at: "2026-12-19T21:44:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/68=1.26 (need >=2)"
margin_diff: -0.735
margin_diff_pct: -36.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.131
max_drawdown_pct: -1.965
chg_30m_pct: 5.131
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.049
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2487 LOLCOIN

Coin: [[LOLCOIN-350cec10]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/68=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $41,358 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/68=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.131%, max drawdown -1.965%, 30m change 5.131%, first touch neither, hypothetical exit F6_TIME 3.049% → WIN
