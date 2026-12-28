---
near_miss: "NM-0294"
symbol: "Quant"
contract: "0xDe06d7f1e90d95440D8cd574fC1cD3B6b0ddB777"
detected_at: "2026-12-08T12:53:16-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.60 (need >=0.82)"
margin_diff: -0.219
margin_diff_pct: -26.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.815
max_drawdown_pct: -0.201
chg_30m_pct: 0.503
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.487
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0294 Quant

Coin: [[Quant-de06b777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.60 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +169% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.60 (need >=0.82)
- [[Rule F3]] PASS: liq $20,401 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/42=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.815%, max drawdown -0.201%, 30m change 0.503%, first touch neither, hypothetical exit F6_TIME -1.487% → LOSS
