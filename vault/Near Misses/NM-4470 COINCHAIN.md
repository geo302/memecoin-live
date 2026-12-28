---
near_miss: "NM-4470"
symbol: "COINCHAIN"
contract: "0x7D03E5d49760f9F0F094b5fbAee84D41f5878f27"
detected_at: "2026-12-24T20:49:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/48=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.222
max_drawdown_pct: 0.0
chg_30m_pct: 18.176
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.624
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4470 COINCHAIN

Coin: [[COINCHAIN-7d038f27]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/48=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +168% (need +50..+300), 1h +168% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $38,570 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/48=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.222%, max drawdown 0.0%, 30m change 18.176%, first touch TP, hypothetical exit TP 28.624% → WIN
