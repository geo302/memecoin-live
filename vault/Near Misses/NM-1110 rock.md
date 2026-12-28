---
near_miss: "NM-1110"
symbol: "rock"
contract: "0x139a7634B295Ede3BB070392C071Ad041680AD0B"
detected_at: "2026-12-16T13:14:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/72=1.18 (need >=2)"
margin_diff: -0.819
margin_diff_pct: -40.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.079
max_drawdown_pct: 0.0
chg_30m_pct: 17.079
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.76
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1110 rock

Coin: [[rock-139aad0b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/72=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $32,536 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/72=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.079%, max drawdown 0.0%, 30m change 17.079%, first touch neither, hypothetical exit TIME_30M 14.76% → WIN
