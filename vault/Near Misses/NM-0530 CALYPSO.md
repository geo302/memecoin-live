---
near_miss: "NM-0530"
symbol: "CALYPSO"
contract: "0x555Cfa42Cc010fEd5D4c63E67b7B637a5C6BDB07"
detected_at: "2026-12-12T20:24:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 193/101=1.91 (need >=2)"
margin_diff: -0.089
margin_diff_pct: -4.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.015
max_drawdown_pct: -48.718
chg_30m_pct: -39.59
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.751
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0530 CALYPSO

Coin: [[CALYPSO-555cdb07]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 193/101=1.91 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +61.11% (need +50..+300), 1h +656% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $66,534 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 193/101=1.91 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.015%, max drawdown -48.718%, 30m change -39.59%, first touch SL, hypothetical exit STOP -12.751% → LOSS
