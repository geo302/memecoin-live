---
near_miss: "NM-0880"
symbol: "DMR"
contract: "0x3890ed95546bC64069B171E971d65E32B68c6F38"
detected_at: "2026-12-15T18:09:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/65=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.624
max_drawdown_pct: 0.0
chg_30m_pct: 8.624
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.473
hypothetical_outcome: "WIN"
smart_wallet_count: 19
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0880 DMR

Coin: [[DMR-38906f38]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/65=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,394 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/65=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.624%, max drawdown 0.0%, 30m change 8.624%, first touch neither, hypothetical exit F6_TIME 6.473% → WIN
