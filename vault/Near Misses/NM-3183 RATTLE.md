---
near_miss: "NM-3183"
symbol: "RATTLE"
contract: "0xE103f172387c19f515E605d4fb64dA1dBe0DCcCC"
detected_at: "2026-12-21T14:35:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 695/548=1.27 (need >=2)"
margin_diff: -0.732
margin_diff_pct: -36.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 32.216
max_drawdown_pct: -22.386
chg_30m_pct: 11.818
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.002
hypothetical_outcome: "LOSS"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3183 RATTLE

Coin: [[RATTLE-e103cccc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 695/548=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.21% (need +50..+300), 1h +270% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.32 (need >=0.82)
- [[Rule F3]] PASS: liq $49,979 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 695/548=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.85 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 25.8%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 32.216%, max drawdown -22.386%, 30m change 11.818%, first touch SL, hypothetical exit STOP -11.002% → LOSS
