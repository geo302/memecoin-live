---
near_miss: "NM-0917"
symbol: "Freefall"
contract: "0x02E509c7FDcFa24D7d706351082F24d31db1c066"
detected_at: "2026-12-15T21:11:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/80=1.09 (need >=2)"
margin_diff: -0.913
margin_diff_pct: -45.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.952
chg_30m_pct: -2.952
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.874
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0917 Freefall

Coin: [[Freefall-02e5c066]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/80=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $33,218 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/80=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.952%, 30m change -2.952%, first touch neither, hypothetical exit F6_TIME -4.874% → LOSS
