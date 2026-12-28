---
near_miss: "NM-5102"
symbol: "mewzilla"
contract: "0x09A0B1b48b0C2759f92c3bcd5C0Da037d629F36f"
detected_at: "2026-12-26T10:39:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/50=1.40 (need >=2)"
margin_diff: -0.6
margin_diff_pct: -30.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.095
max_drawdown_pct: -3.172
chg_30m_pct: 4.095
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.033
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5102 mewzilla

Coin: [[mewzilla-09a0f36f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/50=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $40,517 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/50=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.095%, max drawdown -3.172%, 30m change 4.095%, first touch neither, hypothetical exit F6_TIME 2.033% → WIN
