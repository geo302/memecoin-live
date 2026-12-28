---
near_miss: "NM-1865"
symbol: "NEEL"
contract: "0xB7c36b4D312832f4725b4762Cb480b101e5955D1"
detected_at: "2026-12-18T14:56:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/77=1.04 (need >=2)"
margin_diff: -0.961
margin_diff_pct: -48.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.252
max_drawdown_pct: 0.0
chg_30m_pct: 14.074
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.815
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1865 NEEL

Coin: [[NEEL-b7c355d1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/77=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $38,920 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/77=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.252%, max drawdown 0.0%, 30m change 14.074%, first touch neither, hypothetical exit TIME_30M 11.815% → WIN
