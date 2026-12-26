---
near_miss: "NM-2310"
symbol: "VYCKA"
contract: "0xe419ce2c2b72c71e0017b59db50c43d9b3c673f6"
detected_at: "2026-12-19T12:19:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 51/38=1.34 (need >=2)"
margin_diff: -0.658
margin_diff_pct: -32.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 69.478
max_drawdown_pct: 0.0
chg_30m_pct: 69.478
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.235
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2310 VYCKA

Coin: [[VYCKA-e41973f6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 51/38=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142.63% (need +50..+300), 1h +142.63% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $27,088 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 51/38=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 69.478%, max drawdown 0.0%, 30m change 69.478%, first touch TP, hypothetical exit TP 44.235% → WIN
