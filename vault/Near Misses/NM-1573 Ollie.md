---
near_miss: "NM-1573"
symbol: "Ollie"
contract: "0xaEFC8Bd6D85e45d08682bF32C9046B293F9889C5"
detected_at: "2026-12-17T19:35:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/65=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.308
max_drawdown_pct: -3.675
chg_30m_pct: 22.308
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.886
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1573 Ollie

Coin: [[Ollie-aefc89c5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/65=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +184% (need +50..+300), 1h +184% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,833 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/65=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.308%, max drawdown -3.675%, 30m change 22.308%, first touch TP, hypothetical exit TP 19.886% → WIN
