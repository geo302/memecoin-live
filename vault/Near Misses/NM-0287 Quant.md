---
near_miss: "NM-0287"
symbol: "Quant"
contract: "0x2e0024C6FDf774e90E3A30a0e334E4c8AcdB5777"
detected_at: "2026-12-08T11:33:56-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.216
margin_diff_pct: -26.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.407
max_drawdown_pct: 0.0
chg_30m_pct: 16.407
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 14.102
hypothetical_outcome: "WIN"
smart_wallet_count: 56
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0287 Quant

Coin: [[Quant-2e005777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +113% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $20,648 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 91/43=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.84 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.407%, max drawdown 0.0%, 30m change 16.407%, first touch neither, hypothetical exit TIME_30M 14.102% → WIN
