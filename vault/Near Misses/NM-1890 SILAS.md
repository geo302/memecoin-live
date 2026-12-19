---
near_miss: "NM-1890"
symbol: "SILAS"
contract: "0x84FF3FC38c3Ec61cbb371597eEf25bC2257a2AC6"
detected_at: "2026-12-18T16:03:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/73=0.99 (need >=2)"
margin_diff: -1.014
margin_diff_pct: -50.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.872
max_drawdown_pct: 0.0
chg_30m_pct: 50.872
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.884
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1890 SILAS

Coin: [[SILAS-84ff2ac6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/73=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $33,704 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/73=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.872%, max drawdown 0.0%, 30m change 50.872%, first touch TP, hypothetical exit TP 47.884% → WIN
