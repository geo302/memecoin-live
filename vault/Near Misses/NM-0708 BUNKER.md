---
near_miss: "NM-0708"
symbol: "BUNKER"
contract: "0x4E7513FeDa490848672880e4759d420759BF8967"
detected_at: "2026-12-14T08:29:02-05:00"
failed_check: "F1"
failed_detail: "5m +1408% (need +50..+300), 1h +1408% (need <= +3500)"
margin_diff: 1108.0
margin_diff_pct: 369.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 154.444
max_drawdown_pct: -43.657
chg_30m_pct: 114.525
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -44.772
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0708 BUNKER

Coin: [[BUNKER-4e758967]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +1408% (need +50..+300), 1h +1408% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +1408% (need +50..+300), 1h +1408% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $44,492 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 94/43=2.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 154.444%, max drawdown -43.657%, 30m change 114.525%, first touch SL, hypothetical exit BREAKEVEN -44.772% → LOSS
