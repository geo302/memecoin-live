---
near_miss: "NM-3092"
symbol: "YOKAI"
contract: "0x5D2c51F111c185e8560e783B47326F3719dC7338"
detected_at: "2026-12-21T09:06:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 100/99=1.01 (need >=2)"
margin_diff: -0.99
margin_diff_pct: -49.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.801
max_drawdown_pct: 0.0
chg_30m_pct: 1.801
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.215
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3092 YOKAI

Coin: [[YOKAI-5d2c7338]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 100/99=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +197% (need +50..+300), 1h +197% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.34 (need >=0.82)
- [[Rule F3]] PASS: liq $38,683 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 100/99=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.801%, max drawdown 0.0%, 30m change 1.801%, first touch neither, hypothetical exit F6_TIME -0.215% → LOSS
