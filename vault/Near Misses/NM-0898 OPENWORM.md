---
near_miss: "NM-0898"
symbol: "OPENWORM"
contract: "0xbD76C8f40EC2E80Eb3e21668ee906373FcFF4443"
detected_at: "2026-12-15T19:51:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/83=1.16 (need >=2)"
margin_diff: -0.843
margin_diff_pct: -42.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.474
max_drawdown_pct: 0.0
chg_30m_pct: 32.474
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.851
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0898 OPENWORM

Coin: [[OPENWORM-bd764443]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/83=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $34,630 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/83=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 32.474%, max drawdown 0.0%, 30m change 32.474%, first touch TP, hypothetical exit TP 29.851% → WIN
