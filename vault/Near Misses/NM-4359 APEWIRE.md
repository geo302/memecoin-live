---
near_miss: "NM-4359"
symbol: "APEWIRE"
contract: "0x0fF6a0fe2B21e4680c5c9C1E64B6E05041FAC54c"
detected_at: "2026-12-24T14:49:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/62=1.23 (need >=2)"
margin_diff: -0.774
margin_diff_pct: -38.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.355
chg_30m_pct: -0.412
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.384
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4359 APEWIRE

Coin: [[APEWIRE-0ff6c54c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/62=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +237% (need +50..+300), 1h +237% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $42,327 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/62=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.355%, 30m change -0.412%, first touch neither, hypothetical exit F6_TIME -2.384% → LOSS
