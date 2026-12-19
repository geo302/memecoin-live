---
near_miss: "NM-0282"
symbol: "Quant"
contract: "0x42e07DC02be87C2D0d72c48B3A56551F6c435777"
detected_at: "2026-12-08T10:44:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.61 (need >=0.82)"
margin_diff: -0.206
margin_diff_pct: -25.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.435
max_drawdown_pct: 0.0
chg_30m_pct: 1.435
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.573
hypothetical_outcome: "LOSS"
smart_wallet_count: 49
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0282 Quant

Coin: [[Quant-42e05777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.61 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +110% (need +50..+300), 1h +239% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.61 (need >=0.82)
- [[Rule F3]] PASS: liq $20,837 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 98/47=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.78 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.435%, max drawdown 0.0%, 30m change 1.435%, first touch neither, hypothetical exit F6_TIME -0.573% → LOSS
