---
near_miss: "NM-4304"
symbol: "RAIL"
contract: "0x70D10142f6f8B7F76C511cC3FfF5664c6f0c71cB"
detected_at: "2026-12-24T11:25:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/65=1.26 (need >=2)"
margin_diff: -0.738
margin_diff_pct: -36.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.314
max_drawdown_pct: -2.737
chg_30m_pct: 4.314
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.248
hypothetical_outcome: "WIN"
smart_wallet_count: 32
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4304 RAIL

Coin: [[RAIL-70d171cb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/65=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +262% (need +50..+300), 1h +262% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $45,321 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/65=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.314%, max drawdown -2.737%, 30m change 4.314%, first touch neither, hypothetical exit F6_TIME 2.248% → WIN
