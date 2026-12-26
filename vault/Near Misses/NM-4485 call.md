---
near_miss: "NM-4485"
symbol: "call"
contract: "0x9160b47C6e0b6E608D25F6Bd19fE5f144dc36cb6"
detected_at: "2026-12-24T21:45:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 70/52=1.35 (need >=2)"
margin_diff: -0.654
margin_diff_pct: -32.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.483
max_drawdown_pct: -5.924
chg_30m_pct: 2.758
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -7.787
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4485 call

Coin: [[call-91606cb6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 70/52=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $42,994 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 70/52=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.483%, max drawdown -5.924%, 30m change 2.758%, first touch neither, hypothetical exit BREAKEVEN -7.787% → LOSS
