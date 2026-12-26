---
near_miss: "NM-1590"
symbol: "Ollie"
contract: "0xD16237DeBfE65F078812951cF3daEECCa1f49FA2"
detected_at: "2026-12-17T20:43:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/79=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.626
chg_30m_pct: -8.626
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -10.436
hypothetical_outcome: "LOSS"
smart_wallet_count: 10
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1590 Ollie

Coin: [[Ollie-d1629fa2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/79=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +233% (need +50..+300), 1h +233% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $39,941 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/79=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.626%, 30m change -8.626%, first touch neither, hypothetical exit F6_TIME -10.436% → LOSS
