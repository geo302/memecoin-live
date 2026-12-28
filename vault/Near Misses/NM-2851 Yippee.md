---
near_miss: "NM-2851"
symbol: "Yippee"
contract: "0x9561cc7d2A05664301D4D7A5aA8Afa259E3EcCe3"
detected_at: "2026-12-20T15:47:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 105/83=1.27 (need >=2)"
margin_diff: -0.735
margin_diff_pct: -36.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.883
chg_30m_pct: -10.883
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.648
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2851 Yippee

Coin: [[Yippee-9561cce3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 105/83=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +260% (need +50..+300), 1h +260% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.98 (need >=0.82)
- [[Rule F3]] PASS: liq $44,189 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 105/83=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.51 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.883%, 30m change -10.883%, first touch SL, hypothetical exit STOP -12.648% → LOSS
