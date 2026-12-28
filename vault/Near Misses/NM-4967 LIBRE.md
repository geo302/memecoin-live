---
near_miss: "NM-4967"
symbol: "LIBRE"
contract: "0x145CC1Af8e82777956c271Bd9208dFFC8149eF66"
detected_at: "2026-12-26T02:13:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/52=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.453
max_drawdown_pct: 0.0
chg_30m_pct: 56.815
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.316
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4967 LIBRE

Coin: [[LIBRE-145cef66]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/52=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $37,873 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/52=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 58.453%, max drawdown 0.0%, 30m change 56.815%, first touch TP, hypothetical exit TP 55.316% → WIN
