---
near_miss: "NM-0276"
symbol: "BASKET"
contract: "0xBA6f9641a40C0313a2f994F00E319884Fe032201"
detected_at: "2026-12-08T10:13:12-05:00"
failed_check: "F3"
failed_detail: "liq $11,191 (need >=$20,000; filter (c) >=$20,000 FAIL)"
margin_diff: -8809
margin_diff_pct: -44.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.097
max_drawdown_pct: -48.722
chg_30m_pct: -34.514
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -24.715
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0276 BASKET

Coin: [[BASKET-ba6f2201]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $11,191 (need >=$20,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] FAIL: liq $11,191 (need >=$20,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 83/18=4.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.097%, max drawdown -48.722%, 30m change -34.514%, first touch SL, hypothetical exit STOP -24.715% → LOSS
