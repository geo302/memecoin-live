---
near_miss: "NM-3565"
symbol: "botbook"
contract: "0xDB707Aa45D5bC122F7EA4593b0C92d8012fAcFcF"
detected_at: "2026-12-22T14:35:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 84/67=1.25 (need >=2)"
margin_diff: -0.746
margin_diff_pct: -37.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.76
chg_30m_pct: -3.533
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.444
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3565 botbook

Coin: [[botbook-db70cfcf]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 84/67=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +273% (need +50..+300), 1h +273% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $42,851 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 84/67=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.76%, 30m change -3.533%, first touch neither, hypothetical exit F6_TIME -5.444% → LOSS
