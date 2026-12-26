---
near_miss: "NM-4836"
symbol: "PEPE++"
contract: "0x0bC0e8694b5FA359860DD91d025F4Fa99e62555d"
detected_at: "2026-12-25T19:54:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/61=1.36 (need >=2)"
margin_diff: -0.639
margin_diff_pct: -31.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.305
max_drawdown_pct: -2.956
chg_30m_pct: 21.305
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.903
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4836 PEPE

Coin: [[PEPE-0bc0555d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/61=1.36 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $41,440 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/61=1.36 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.305%, max drawdown -2.956%, 30m change 21.305%, first touch TP, hypothetical exit TP 18.903% → WIN
