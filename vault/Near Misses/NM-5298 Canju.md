---
near_miss: "NM-5298"
symbol: "Canju"
contract: "0x60c7723D2B605cD9E3382B414c2e27E99d30b2c2"
detected_at: "2026-12-26T21:09:17-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.53 (need >=0.82)"
margin_diff: -0.291
margin_diff_pct: -35.49
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -11.094
chg_30m_pct: -11.094
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.854
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-5298 Canju

Coin: [[Canju-60c7b2c2]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.53 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +115% (need +50..+300), 1h +115% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.53 (need >=0.82)
- [[Rule F3]] PASS: liq $34,908 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/26=2.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -11.094%, 30m change -11.094%, first touch SL, hypothetical exit STOP -12.854% → LOSS
