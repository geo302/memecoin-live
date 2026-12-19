---
near_miss: "NM-1206"
symbol: "Joyride"
contract: "0x1119cf3B2A6C061Bf26D7E632f03007d582F4E5B"
detected_at: "2026-12-16T20:25:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/97=0.97 (need >=2)"
margin_diff: -1.031
margin_diff_pct: -51.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.519
max_drawdown_pct: 0.0
chg_30m_pct: 0.519
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.471
hypothetical_outcome: "LOSS"
smart_wallet_count: 5
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1206 Joyride

Coin: [[Joyride-11194e5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/97=0.97 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $35,748 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/97=0.97 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.519%, max drawdown 0.0%, 30m change 0.519%, first touch neither, hypothetical exit F6_TIME -1.471% → LOSS
