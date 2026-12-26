---
near_miss: "NM-4353"
symbol: "APEWIRE"
contract: "0x9d339E6fB7f0E6EEC798e77E89037b76F8E1346E"
detected_at: "2026-12-24T14:24:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/50=1.28 (need >=2)"
margin_diff: -0.72
margin_diff_pct: -36.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.843
max_drawdown_pct: 0.0
chg_30m_pct: 28.843
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.705
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4353 APEWIRE

Coin: [[APEWIRE-9d33346e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/50=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +201% (need +50..+300), 1h +201% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $40,087 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/50=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.843%, max drawdown 0.0%, 30m change 28.843%, first touch TP, hypothetical exit TP 20.705% → WIN
