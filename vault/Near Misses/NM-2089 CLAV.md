---
near_miss: "NM-2089"
symbol: "CLAV"
contract: "0x583563428FC0584CF3787e353F8969f556F93998"
detected_at: "2026-12-19T01:53:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 116/70=1.66 (need >=2)"
margin_diff: -0.343
margin_diff_pct: -17.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -10.628
chg_30m_pct: -2.343
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.397
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2089 CLAV

Coin: [[CLAV-58353998]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 116/70=1.66 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +95.98% (need +50..+300), 1h +623% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.74 (need >=0.82)
- [[Rule F3]] PASS: liq $27,363 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 116/70=1.66 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.06 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -10.628%, 30m change -2.343%, first touch SL, hypothetical exit STOP -12.397% → LOSS
