---
near_miss: "NM-3335"
symbol: "Pilly"
contract: "0xdc83c64A9d04201185dF7CdB62A633D9389623EC"
detected_at: "2026-12-22T00:26:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/72=1.18 (need >=2)"
margin_diff: -0.819
margin_diff_pct: -40.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.078
max_drawdown_pct: -1.662
chg_30m_pct: -1.662
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.61
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3335 Pilly

Coin: [[Pilly-dc8323ec]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/72=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +246% (need +50..+300), 1h +246% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $41,398 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/72=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.078%, max drawdown -1.662%, 30m change -1.662%, first touch neither, hypothetical exit F6_TIME -3.61% → LOSS
