---
near_miss: "NM-3265"
symbol: "GOOSE"
contract: "0xb1581A3a4E8c415f0171c0dd880106CC73eBaa01"
detected_at: "2026-12-21T20:25:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 2575/2182=1.18 (need >=2)"
margin_diff: -0.82
margin_diff_pct: -41.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.671
max_drawdown_pct: -31.607
chg_30m_pct: -25.48
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.708
hypothetical_outcome: "LOSS"
smart_wallet_count: 40
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3265 GOOSE

Coin: [[GOOSE-b158aa01]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 2575/2182=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +57.84% (need +50..+300), 1h +464% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 6.39 (need >=0.82)
- [[Rule F3]] PASS: liq $73,655 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 2575/2182=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.671%, max drawdown -31.607%, 30m change -25.48%, first touch SL, hypothetical exit STOP -13.708% → LOSS
