---
near_miss: "NM-0723"
symbol: "SKYNET"
contract: "0x4876B6604C071E5A57C3f3E40193aAA3781b3ba3"
detected_at: "2026-12-14T20:59:22-05:00"
failed_check: "F1"
failed_detail: "5m +4% (need +50..+300), 1h +680% (need <= +3500)"
margin_diff: -46.0
margin_diff_pct: -92.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.714
max_drawdown_pct: -12.313
chg_30m_pct: 42.949
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.153
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0723 SKYNET

Coin: [[SKYNET-48763ba3]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +4% (need +50..+300), 1h +680% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +4% (need +50..+300), 1h +680% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 4.31 (need >=0.82)
- [[Rule F3]] PASS: liq $63,799 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 628/303=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.714%, max drawdown -12.313%, 30m change 42.949%, first touch TP, hypothetical exit TP 20.153% → WIN
