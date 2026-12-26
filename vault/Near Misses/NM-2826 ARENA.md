---
near_miss: "NM-2826"
symbol: "ARENA"
contract: "0x29d979Cce003D1Ce92AA9ac1bc8a95d1DFe1f74C"
detected_at: "2026-12-20T14:50:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/73=1.18 (need >=2)"
margin_diff: -0.822
margin_diff_pct: -41.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.113
max_drawdown_pct: 0.0
chg_30m_pct: 56.113
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.021
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2826 ARENA

Coin: [[ARENA-29d9f74c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/73=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $36,881 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/73=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.113%, max drawdown 0.0%, 30m change 56.113%, first touch TP, hypothetical exit TP 53.021% → WIN
