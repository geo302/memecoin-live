---
near_miss: "NM-4782"
symbol: "GENESIS"
contract: "0x223F56F5b184032535a97794e9f5DD8fFEA74601"
detected_at: "2026-12-25T16:54:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/66=1.14 (need >=2)"
margin_diff: -0.864
margin_diff_pct: -43.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.869
max_drawdown_pct: 0.0
chg_30m_pct: 63.992
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.573
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4782 GENESIS

Coin: [[GENESIS-223f4601]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/66=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +148% (need +50..+300), 1h +148% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $37,623 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/66=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.869%, max drawdown 0.0%, 30m change 63.992%, first touch TP, hypothetical exit TP 26.573% → WIN
