---
near_miss: "NM-3318"
symbol: "GOOSE"
contract: "0x7C023CA81cC3a5D43e7148A777fbEa2Ea1413654"
detected_at: "2026-12-21T23:25:14-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.31 (need >=0.82)"
margin_diff: -0.506
margin_diff_pct: -61.71
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 107.324
max_drawdown_pct: 0.0
chg_30m_pct: 70.571
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.322
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-3318 GOOSE

Coin: [[GOOSE-7c023654]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.31 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +101% (need +50..+300), 1h +101% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.31 (need >=0.82)
- [[Rule F3]] PASS: liq $27,674 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 27/7=3.86 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 107.324%, max drawdown 0.0%, 30m change 70.571%, first touch TP, hypothetical exit TP 28.322% → WIN
