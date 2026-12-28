---
near_miss: "NM-5331"
symbol: "Hedwig"
contract: "0x0c886876e744d7Fb4b17C3E6D2f90cE234090d30"
detected_at: "2026-12-26T23:10:15-05:00"
failed_check: "F1"
failed_detail: "5m +314% (need +50..+300), 1h +314% (need <= +3500)"
margin_diff: 14.0
margin_diff_pct: 4.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.043
max_drawdown_pct: -15.639
chg_30m_pct: 17.043
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -11.921
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-5331 Hedwig

Coin: [[Hedwig-0c880d30]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +314% (need +50..+300), 1h +314% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +314% (need +50..+300), 1h +314% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $20,938 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 65/28=2.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.043%, max drawdown -15.639%, 30m change 17.043%, first touch SL, hypothetical exit STOP -11.921% → LOSS
