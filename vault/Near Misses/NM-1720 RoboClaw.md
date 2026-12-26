---
near_miss: "NM-1720"
symbol: "RoboClaw"
contract: "0x2d26AA6c799D3F18a96caBFF2B3e3624d71bCBa6"
detected_at: "2026-12-18T06:45:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/65=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.592
max_drawdown_pct: 0.0
chg_30m_pct: 37.592
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.868
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1720 RoboClaw

Coin: [[RoboClaw-2d26cba6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/65=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,270 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/65=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.592%, max drawdown 0.0%, 30m change 37.592%, first touch TP, hypothetical exit TP 34.868% → WIN
