---
near_miss: "NM-3316"
symbol: "RUBY"
contract: "0xcec14FC38b4ce57F760dd74085ab5CA7F1D50Ba3"
detected_at: "2026-12-21T23:21:51-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.33 (need >=0.82)"
margin_diff: -0.49
margin_diff_pct: -59.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.622
max_drawdown_pct: -9.378
chg_30m_pct: 15.622
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -11.172
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-3316 RUBY

Coin: [[RUBY-cec10ba3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.33 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +192% (need +50..+300), 1h +192% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.33 (need >=0.82)
- [[Rule F3]] PASS: liq $36,817 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 48/14=3.43 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 16.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 15.622%, max drawdown -9.378%, 30m change 15.622%, first touch SL, hypothetical exit BREAKEVEN -11.172% → LOSS
