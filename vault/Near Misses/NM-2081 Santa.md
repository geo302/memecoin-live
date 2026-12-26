---
near_miss: "NM-2081"
symbol: "Santa"
contract: "0xFDEB99538D9973c0D4CE1aD34bb4477A82C068bd"
detected_at: "2026-12-19T01:33:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/58=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 45.741
max_drawdown_pct: 0.0
chg_30m_pct: 45.741
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.665
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2081 Santa

Coin: [[Santa-fdeb68bd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/58=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +138% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $36,251 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/58=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 45.741%, max drawdown 0.0%, 30m change 45.741%, first touch TP, hypothetical exit TP 25.665% → WIN
