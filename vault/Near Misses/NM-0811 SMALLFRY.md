---
near_miss: "NM-0811"
symbol: "SMALLFRY"
contract: "0x56424a9CF93bD073ba65a46039e73fD3EEFF3ca0"
detected_at: "2026-12-15T12:14:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/81=1.16 (need >=2)"
margin_diff: -0.84
margin_diff_pct: -42.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.226
max_drawdown_pct: 0.0
chg_30m_pct: 14.226
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.964
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0811 SMALLFRY

Coin: [[SMALLFRY-56423ca0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/81=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $34,614 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/81=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.226%, max drawdown 0.0%, 30m change 14.226%, first touch neither, hypothetical exit TIME_30M 11.964% → WIN
