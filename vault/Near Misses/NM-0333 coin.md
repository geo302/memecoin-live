---
near_miss: "NM-0333"
symbol: "你好"
contract: "0x8C45F199B9E1da583a6daffd39C036C8b8bA6777"
detected_at: "2026-12-09T11:23:35-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.206
margin_diff_pct: -25.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.686
max_drawdown_pct: -0.588
chg_30m_pct: -0.588
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.556
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0333 coin

Coin: [[coin-8c456777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +106% (need +50..+300), 1h +234% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $22,334 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 93/43=2.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.94 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.686%, max drawdown -0.588%, 30m change -0.588%, first touch neither, hypothetical exit F6_TIME -2.556% → LOSS
