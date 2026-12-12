---
near_miss: "NM-0490"
symbol: "ANT"
contract: "0xC291AaAE3B0fA4A9BFAF45D29738675fbd556FF8"
detected_at: "2026-12-12T14:25:30-05:00"
failed_check: "F1"
failed_detail: "5m +384% (need +50..+300), 1h +384% (need <= +3500)"
margin_diff: 84.0
margin_diff_pct: 28.0
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 31.128
max_drawdown_pct: -1.822
chg_30m_pct: null
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.531
hypothetical_outcome: null
smart_wallet_count: 27
tags: ["near-miss", "failed/F1", "tracking"]
---
# Near miss NM-0490 ANT

Coin: [[ANT-c2916ff8]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +384% (need +50..+300), 1h +384% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +384% (need +50..+300), 1h +384% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $20,906 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/26=2.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status tracking, max gain 31.128%, max drawdown -1.822%, 30m change None%, first touch TP, hypothetical exit TP 28.531% → tracking
