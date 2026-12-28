---
near_miss: "NM-3046"
symbol: "EMBERVANE"
contract: "0x041469Aa35F8dF15D248d90A084E109d3280db5b"
detected_at: "2026-12-21T05:54:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/69=1.17 (need >=2)"
margin_diff: -0.826
margin_diff_pct: -41.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.824
max_drawdown_pct: -7.351
chg_30m_pct: -7.351
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -8.828
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3046 EMBERVANE

Coin: [[EMBERVANE-0414db5b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/69=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +193% (need +50..+300), 1h +193% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,433 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/69=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.824%, max drawdown -7.351%, 30m change -7.351%, first touch neither, hypothetical exit BREAKEVEN -8.828% → LOSS
