---
near_miss: "NM-4888"
symbol: "POKE"
contract: "0x7383F9e2cB10A36e90EeB023574B539C25f55F9C"
detected_at: "2026-12-25T22:30:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/71=1.23 (need >=2)"
margin_diff: -0.775
margin_diff_pct: -38.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.619
max_drawdown_pct: 0.0
chg_30m_pct: 24.619
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.152
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4888 POKE

Coin: [[POKE-73835f9c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/71=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +234% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $43,175 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/71=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.619%, max drawdown 0.0%, 30m change 24.619%, first touch TP, hypothetical exit TP 22.152% → WIN
