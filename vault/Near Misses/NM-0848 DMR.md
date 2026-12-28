---
near_miss: "NM-0848"
symbol: "DMR"
contract: "0x1bb13eEc838E9589AFC17B269a42B009d4E73943"
detected_at: "2026-12-15T15:27:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/70=1.19 (need >=2)"
margin_diff: -0.814
margin_diff_pct: -40.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.567
max_drawdown_pct: 0.0
chg_30m_pct: 2.567
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.536
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0848 DMR

Coin: [[DMR-1bb13943]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/70=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,839 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/70=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.567%, max drawdown 0.0%, 30m change 2.567%, first touch neither, hypothetical exit F6_TIME 0.536% → WIN
