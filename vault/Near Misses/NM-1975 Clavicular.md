---
near_miss: "NM-1975"
symbol: "Clavicular"
contract: "0xC0e332925ec656f7f62392f55C38cCF1D31eB847"
detected_at: "2026-12-18T20:33:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/55=1.18 (need >=2)"
margin_diff: -0.818
margin_diff_pct: -40.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 44.084
max_drawdown_pct: 0.0
chg_30m_pct: 44.084
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 41.231
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1975 Clavicular

Coin: [[Clavicular-c0e3b847]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/55=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +138% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $35,974 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/55=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 44.084%, max drawdown 0.0%, 30m change 44.084%, first touch TP, hypothetical exit TP 41.231% → WIN
