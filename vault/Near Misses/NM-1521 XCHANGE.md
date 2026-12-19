---
near_miss: "NM-1521"
symbol: "XCHANGE"
contract: "0x6f676BE8b3BFe2C4d7303feF9200999573659D4d"
detected_at: "2026-12-17T16:34:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/79=1.15 (need >=2)"
margin_diff: -0.848
margin_diff_pct: -42.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.765
max_drawdown_pct: 0.0
chg_30m_pct: 6.838
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.723
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1521 XCHANGE

Coin: [[XCHANGE-6f679d4d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/79=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $36,398 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/79=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.765%, max drawdown 0.0%, 30m change 6.838%, first touch neither, hypothetical exit F6_TIME 4.723% → WIN
