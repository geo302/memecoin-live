---
near_miss: "NM-1951"
symbol: "TRD"
contract: "0xeC5595cf124Fc5ED02C58fdF2DF4E6540B2B8456"
detected_at: "2026-12-18T19:13:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/52=1.15 (need >=2)"
margin_diff: -0.846
margin_diff_pct: -42.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 59.262
max_drawdown_pct: 0.0
chg_30m_pct: 46.913
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.394
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1951 TRD

Coin: [[TRD-ec558456]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/52=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,940 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/52=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 59.262%, max drawdown 0.0%, 30m change 46.913%, first touch TP, hypothetical exit TP 21.394% → WIN
