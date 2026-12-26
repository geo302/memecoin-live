---
near_miss: "NM-4020"
symbol: "RUDOLPH"
contract: "0x99ce5BBB0F2Bae1BD9ea2298E90E41F9ed322eE1"
detected_at: "2026-12-23T19:26:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/47=1.32 (need >=2)"
margin_diff: -0.681
margin_diff_pct: -34.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.976
max_drawdown_pct: 0.0
chg_30m_pct: 42.976
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.691
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4020 RUDOLPH

Coin: [[RUDOLPH-99ce2ee1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/47=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,388 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/47=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.976%, max drawdown 0.0%, 30m change 42.976%, first touch TP, hypothetical exit TP 37.691% → WIN
