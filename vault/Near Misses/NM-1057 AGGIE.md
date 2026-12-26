---
near_miss: "NM-1057"
symbol: "AGGIE"
contract: "0x9c7d458d2e9159E355Fd6885E05D8976cfC0fA3f"
detected_at: "2026-12-16T08:34:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/79=1.18 (need >=2)"
margin_diff: -0.823
margin_diff_pct: -41.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.388
max_drawdown_pct: 0.0
chg_30m_pct: 13.388
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.143
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1057 AGGIE

Coin: [[AGGIE-9c7dfa3f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/79=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +209% (need +50..+300), 1h +209% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $36,230 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/79=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.388%, max drawdown 0.0%, 30m change 13.388%, first touch neither, hypothetical exit TIME_30M 11.143% → WIN
