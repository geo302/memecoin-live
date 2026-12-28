---
near_miss: "NM-4175"
symbol: "GOAT"
contract: "0xFB245d51e1a55E04E945b0863f786d360b370293"
detected_at: "2026-12-24T03:59:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/52=1.27 (need >=2)"
margin_diff: -0.731
margin_diff_pct: -36.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.614
max_drawdown_pct: -1.083
chg_30m_pct: 21.614
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.206
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4175 GOAT

Coin: [[GOAT-fb240293]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/52=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $41,719 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/52=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.614%, max drawdown -1.083%, 30m change 21.614%, first touch TP, hypothetical exit TP 19.206% → WIN
