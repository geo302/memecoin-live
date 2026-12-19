---
near_miss: "NM-1525"
symbol: "KATAKANA"
contract: "0xfd0F6d4625B2a1d9c54B72FEe10fdb06573afe0f"
detected_at: "2026-12-17T16:45:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/50=1.58 (need >=2)"
margin_diff: -0.42
margin_diff_pct: -21.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.636
chg_30m_pct: -1.472
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.423
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1525 KATAKANA

Coin: [[KATAKANA-fd0ffe0f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/50=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +244% (need +50..+300), 1h +592% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] PASS: liq $25,451 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/50=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.636%, 30m change -1.472%, first touch neither, hypothetical exit F6_TIME -3.423% → LOSS
