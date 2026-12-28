---
near_miss: "NM-1633"
symbol: "ABR"
contract: "0x441D5Ca5E47d38a6DA48b67e34D2FEcdAA612077"
detected_at: "2026-12-18T00:18:24-05:00"
failed_check: "F1"
failed_detail: "5m +440% (need +50..+300), 1h +440% (need <= +3500)"
margin_diff: 140.0
margin_diff_pct: 46.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 350.794
max_drawdown_pct: -30.159
chg_30m_pct: 280.664
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -31.542
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-1633 ABR

Coin: [[ABR-441d2077]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +440% (need +50..+300), 1h +440% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +440% (need +50..+300), 1h +440% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $23,418 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 54/15=3.60 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 17.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 350.794%, max drawdown -30.159%, 30m change 280.664%, first touch SL, hypothetical exit STOP -31.542% → LOSS
