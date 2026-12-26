---
near_miss: "NM-2286"
symbol: "Banthropic"
contract: "0x3FB3C5e456a198e5e594D443CAF338175dF1335F"
detected_at: "2026-12-19T10:57:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/58=1.24 (need >=2)"
margin_diff: -0.759
margin_diff_pct: -37.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.544
max_drawdown_pct: 0.0
chg_30m_pct: 20.544
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.157
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2286 Banthropic

Coin: [[Banthropic-3fb3335f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/58=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,457 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/58=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.544%, max drawdown 0.0%, 30m change 20.544%, first touch neither, hypothetical exit TIME_30M 18.157% → WIN
