---
near_miss: "NM-1976"
symbol: "Clavicular"
contract: "0xaC0D480bBCF270c05BB86c5B15e01d0CAF931149"
detected_at: "2026-12-18T20:37:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/54=1.59 (need >=2)"
margin_diff: -0.407
margin_diff_pct: -20.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.336
max_drawdown_pct: 0.0
chg_30m_pct: 1.336
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.671
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1976 Clavicular

Coin: [[Clavicular-ac0d1149]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/54=1.59 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +632% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.32 (need >=0.82)
- [[Rule F3]] PASS: liq $27,340 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/54=1.59 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.336%, max drawdown 0.0%, 30m change 1.336%, first touch neither, hypothetical exit F6_TIME -0.671% → LOSS
