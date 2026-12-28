---
near_miss: "NM-1651"
symbol: "Decider"
contract: "0x47815f390d51133aC30213a77d6a0A0049835caa"
detected_at: "2026-12-18T01:46:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/58=1.21 (need >=2)"
margin_diff: -0.793
margin_diff_pct: -39.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 43.469
max_drawdown_pct: 0.0
chg_30m_pct: 36.974
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 40.628
hypothetical_outcome: "WIN"
smart_wallet_count: 29
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1651 Decider

Coin: [[Decider-47815caa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/58=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,139 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/58=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 43.469%, max drawdown 0.0%, 30m change 36.974%, first touch TP, hypothetical exit TP 40.628% → WIN
