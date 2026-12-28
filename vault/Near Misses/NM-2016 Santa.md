---
near_miss: "NM-2016"
symbol: "Santa"
contract: "0xd25Ad6979dd6570E888488D844ae1C1591091028"
detected_at: "2026-12-18T22:40:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/69=1.14 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.823
max_drawdown_pct: 0.0
chg_30m_pct: 22.823
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.266
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2016 Santa

Coin: [[Santa-d25a1028]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/69=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +169% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $38,420 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/69=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.823%, max drawdown 0.0%, 30m change 22.823%, first touch TP, hypothetical exit TP 20.266% → WIN
