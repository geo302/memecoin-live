---
near_miss: "NM-1486"
symbol: "AssCoin"
contract: "0xDeD6432772915664360557469A4f34CEC448c628"
detected_at: "2026-12-17T14:34:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 99/97=1.02 (need >=2)"
margin_diff: -0.979
margin_diff_pct: -48.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.559
max_drawdown_pct: -1.616
chg_30m_pct: -1.616
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.564
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1486 AssCoin

Coin: [[AssCoin-ded6c628]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 99/97=1.02 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +178% (need +50..+300), 1h +178% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $37,152 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 99/97=1.02 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.559%, max drawdown -1.616%, 30m change -1.616%, first touch neither, hypothetical exit F6_TIME -3.564% → LOSS
