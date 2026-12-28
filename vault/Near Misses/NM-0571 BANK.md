---
near_miss: "NM-0571"
symbol: "BANK"
contract: "0xDB46338B6c2eE13224B4E50E2935f39c0AE17F00"
detected_at: "2026-12-13T02:56:11-05:00"
failed_check: "F1"
failed_detail: "5m +356% (need +50..+300), 1h +356% (need <= +3500)"
margin_diff: 56.0
margin_diff_pct: 18.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 47.628
max_drawdown_pct: 0.0
chg_30m_pct: 47.628
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.814
hypothetical_outcome: "WIN"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0571 BANK

Coin: [[BANK-db467f00]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +356% (need +50..+300), 1h +356% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +356% (need +50..+300), 1h +356% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $20,743 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/24=2.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 47.628%, max drawdown 0.0%, 30m change 47.628%, first touch TP, hypothetical exit TP 19.814% → WIN
