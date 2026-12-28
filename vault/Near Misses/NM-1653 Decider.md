---
near_miss: "NM-1653"
symbol: "Decider"
contract: "0xac8E387bEC019197A40AEe78227371a447C4FB4A"
detected_at: "2026-12-18T01:53:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/67=1.12 (need >=2)"
margin_diff: -0.881
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.806
max_drawdown_pct: 0.0
chg_30m_pct: 20.806
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.414
hypothetical_outcome: "WIN"
smart_wallet_count: 43
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1653 Decider

Coin: [[Decider-ac8efb4a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/67=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $34,597 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/67=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.806%, max drawdown 0.0%, 30m change 20.806%, first touch neither, hypothetical exit TIME_30M 18.414% → WIN
