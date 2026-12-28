---
near_miss: "NM-0660"
symbol: "BROK"
contract: "0x02EA7317b68AbB4e5f855FBa5f50DEe22b0Efb07"
detected_at: "2026-12-13T21:24:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 360/212=1.70 (need >=2)"
margin_diff: -0.302
margin_diff_pct: -15.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -38.125
chg_30m_pct: -34.066
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.823
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0660 BROK

Coin: [[BROK-02eafb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 360/212=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +50.17% (need +50..+300), 1h +829% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.00 (need >=0.82)
- [[Rule F3]] PASS: liq $75,072 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 360/212=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -38.125%, 30m change -34.066%, first touch SL, hypothetical exit STOP -12.823% → LOSS
