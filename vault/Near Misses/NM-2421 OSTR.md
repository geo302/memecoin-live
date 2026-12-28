---
near_miss: "NM-2421"
symbol: "OSTR"
contract: "0xa740dFf19C9b749b5fe5a527786Af4955c10A7fe"
detected_at: "2026-12-19T18:16:42-05:00"
failed_check: "F4"
failed_detail: "buys/sells 128/94=1.36 (need >=2)"
margin_diff: -0.638
margin_diff_pct: -31.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.257
max_drawdown_pct: 0.0
chg_30m_pct: 34.257
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.598
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2421 OSTR

Coin: [[OSTR-a740a7fe]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 128/94=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155% (need +50..+300), 1h +732% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.11 (need >=0.82)
- [[Rule F3]] PASS: liq $29,282 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 128/94=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.257%, max drawdown 0.0%, 30m change 34.257%, first touch TP, hypothetical exit TP 31.598% → WIN
