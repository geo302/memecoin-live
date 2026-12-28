---
near_miss: "NM-1383"
symbol: "Coin"
contract: "0x2f25562a7Ecd43a9F1eB8790E683f1a9C7B0c101"
detected_at: "2026-12-17T08:04:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 491/321=1.53 (need >=2)"
margin_diff: -0.47
margin_diff_pct: -23.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 66.825
max_drawdown_pct: -24.257
chg_30m_pct: 11.185
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 24.803
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1383 Coin

Coin: [[Coin-2f25c101]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 491/321=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +105% (need +50..+300), 1h +982% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.54 (need >=0.82)
- [[Rule F3]] PASS: liq $25,669 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 491/321=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 66.825%, max drawdown -24.257%, 30m change 11.185%, first touch TP, hypothetical exit TP 24.803% → WIN
