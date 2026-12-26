---
near_miss: "NM-4932"
symbol: "FlyTrader"
contract: "0x1C7d9C6C161C7a28D5afd4b663184f59E5aF2355"
detected_at: "2026-12-26T00:29:56-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/59=1.32 (need >=2)"
margin_diff: -0.678
margin_diff_pct: -33.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.279
max_drawdown_pct: -12.831
chg_30m_pct: 0.279
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.557
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4932 FlyTrader

Coin: [[FlyTrader-1c7d2355]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/59=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +267% (need +50..+300), 1h +267% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $44,913 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/59=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.279%, max drawdown -12.831%, 30m change 0.279%, first touch SL, hypothetical exit STOP -14.557% → LOSS
