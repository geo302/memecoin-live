---
near_miss: "NM-0108"
symbol: "ACR"
contract: "0xa454Ec43f0C2754DdE3F10bC01Eb04128c733F68"
detected_at: "2026-12-03T02:22:45-05:00"
failed_check: "F1"
failed_detail: "5m +10.83% (need +50..+150)"
margin_diff: -39.17
margin_diff_pct: -78.34
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 97.843
max_drawdown_pct: -22.321
chg_30m_pct: 95.946
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -22.872
hypothetical_outcome: "LOSS"
smart_wallet_count: 80
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0108 ACR

Coin: [[ACR-a4543f68]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +10.83% (need +50..+150)

## All checks
- [[Rule F1]] FAIL: 5m +10.83% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.85 (need >=0.82)
- [[Rule F3]] PASS: liq $35,289 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 142/68=2.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.74 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 97.843%, max drawdown -22.321%, 30m change 95.946%, first touch SL, hypothetical exit STOP -22.872% → LOSS
