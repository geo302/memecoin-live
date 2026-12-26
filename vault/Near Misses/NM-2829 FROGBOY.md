---
near_miss: "NM-2829"
symbol: "FROGBOY"
contract: "0x03aCDB0Aea191b829B3E47Aef801bd97617E7b11"
detected_at: "2026-12-20T14:56:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/67=1.19 (need >=2)"
margin_diff: -0.806
margin_diff_pct: -40.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.585
max_drawdown_pct: 0.0
chg_30m_pct: 21.585
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.178
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2829 FROGBOY

Coin: [[FROGBOY-03ac7b11]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/67=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $36,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/67=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.585%, max drawdown 0.0%, 30m change 21.585%, first touch TP, hypothetical exit TP 19.178% → WIN
