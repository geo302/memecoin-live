---
near_miss: "NM-1326"
symbol: "ADM"
contract: "0xA7B3E9f92E116D59cc77D25cb96B21f5423E1EE5"
detected_at: "2026-12-17T05:03:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/66=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.427
max_drawdown_pct: -0.305
chg_30m_pct: 25.427
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.943
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1326 ADM

Coin: [[ADM-a7b31ee5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/66=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $37,297 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/66=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.427%, max drawdown -0.305%, 30m change 25.427%, first touch TP, hypothetical exit TP 22.943% → WIN
