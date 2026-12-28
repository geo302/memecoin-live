---
near_miss: "NM-0107"
symbol: "ACR"
contract: "0xa454Ec43f0C2754DdE3F10bC01Eb04128c733F68"
detected_at: "2026-12-03T01:52:18-05:00"
failed_check: "F3"
failed_detail: "liq $20,983 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -9017
margin_diff_pct: -30.06
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 268.467
max_drawdown_pct: -6.873
chg_30m_pct: 148.657
tp_before_sl: true
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -1.386
hypothetical_outcome: "LOSS"
smart_wallet_count: 40
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0107 ACR

Coin: [[ACR-a4543f68]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $20,983 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +87.03% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] FAIL: liq $20,983 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 52/19=2.74 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 268.467%, max drawdown -6.873%, 30m change 148.657%, first touch TP, hypothetical exit BREAKEVEN -1.386% → LOSS
