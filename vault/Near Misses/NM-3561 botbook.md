---
near_miss: "NM-3561"
symbol: "botbook"
contract: "0x3863423E9dA68c65ABBd0c555332748E90Ee8B0d"
detected_at: "2026-12-22T14:19:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/53=1.25 (need >=2)"
margin_diff: -0.755
margin_diff_pct: -37.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 28.781
max_drawdown_pct: 0.0
chg_30m_pct: 28.781
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.163
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3561 botbook

Coin: [[botbook-38638b0d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/53=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $37,240 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/53=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 28.781%, max drawdown 0.0%, 30m change 28.781%, first touch TP, hypothetical exit TP 19.163% → WIN
