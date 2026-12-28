---
near_miss: "NM-3392"
symbol: "RYOSHI"
contract: "0x18083E20865E76d22528bC937783876FB27b7c83"
detected_at: "2026-12-22T03:47:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/63=1.29 (need >=2)"
margin_diff: -0.714
margin_diff_pct: -35.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.852
chg_30m_pct: -7.852
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -9.676
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3392 RYOSHI

Coin: [[RYOSHI-18087c83]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/63=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +233% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $40,246 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/63=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.852%, 30m change -7.852%, first touch neither, hypothetical exit F6_TIME -9.676% → LOSS
