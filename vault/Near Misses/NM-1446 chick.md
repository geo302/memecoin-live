---
near_miss: "NM-1446"
symbol: "chick"
contract: "0x6b69694BE3c30b91E72748030249E7fa9b42A046"
detected_at: "2026-12-17T12:23:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/60=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.463
max_drawdown_pct: -11.221
chg_30m_pct: -11.221
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.979
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1446 chick

Coin: [[chick-6b69a046]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/60=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +241% (need +50..+300), 1h +241% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $41,593 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/60=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.463%, max drawdown -11.221%, 30m change -11.221%, first touch SL, hypothetical exit STOP -12.979% → LOSS
