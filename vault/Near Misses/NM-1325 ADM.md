---
near_miss: "NM-1325"
symbol: "ADM"
contract: "0xAf2d0e1FC8870078ED216C3787B323f6B1149F6e"
detected_at: "2026-12-17T05:00:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/76=1.20 (need >=2)"
margin_diff: -0.803
margin_diff_pct: -40.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.585
max_drawdown_pct: -3.357
chg_30m_pct: 6.585
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.474
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1325 ADM

Coin: [[ADM-af2d9f6e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/76=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $36,205 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/76=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.585%, max drawdown -3.357%, 30m change 6.585%, first touch neither, hypothetical exit F6_TIME 4.474% → WIN
