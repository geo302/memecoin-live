---
near_miss: "NM-1938"
symbol: "e/opt"
contract: "0x72070dfdbCdf8Fa6c587C563EeA42F4A75f0db53"
detected_at: "2026-12-18T18:35:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/57=1.53 (need >=2)"
margin_diff: -0.474
margin_diff_pct: -23.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.613
max_drawdown_pct: 0.0
chg_30m_pct: 0.613
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.379
hypothetical_outcome: "LOSS"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1938 eopt

Coin: [[eopt-7207db53]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/57=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +208% (need +50..+300), 1h +613% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.43 (need >=0.82)
- [[Rule F3]] PASS: liq $26,329 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/57=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.613%, max drawdown 0.0%, 30m change 0.613%, first touch neither, hypothetical exit F6_TIME -1.379% → LOSS
