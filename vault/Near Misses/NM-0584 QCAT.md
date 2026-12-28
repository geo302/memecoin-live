---
near_miss: "NM-0584"
symbol: "QCAT"
contract: "0x51afcA142F5EA5eb6fEBf08DB46B31Fe97606302"
detected_at: "2026-12-13T05:00:35-05:00"
failed_check: "F1"
failed_detail: "5m +497% (need +50..+300), 1h +497% (need <= +3500)"
margin_diff: 197.0
margin_diff_pct: 65.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.843
max_drawdown_pct: -5.733
chg_30m_pct: 12.416
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -7.6
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0584 QCAT

Coin: [[QCAT-51af6302]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +497% (need +50..+300), 1h +497% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +497% (need +50..+300), 1h +497% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $23,610 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/27=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.843%, max drawdown -5.733%, 30m change 12.416%, first touch neither, hypothetical exit BREAKEVEN -7.6% → LOSS
