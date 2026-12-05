---
near_miss: "NM-0060"
symbol: "DINO"
contract: "0x3808fE006b75b7DF7f356b7742d0f4943499eF08"
detected_at: "2026-11-28T10:57:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 585/356=1.64 (need >=2.3)"
margin_diff: -0.657
margin_diff_pct: -28.57
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 409.591
max_drawdown_pct: 0.0
chg_30m_pct: 409.591
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.586
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0060 DINO

Coin: [[DINO-3808ef08]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 585/356=1.64 (need >=2.3)

## All checks
- [[Rule F1]] PASS: 5m +108% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 8.50 (need >=0.82)
- [[Rule F3]] PASS: liq $43,797 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 585/356=1.64 (need >=2.3)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 409.591%, max drawdown 0.0%, 30m change 409.591%, first touch TP, hypothetical exit TP 33.586% → WIN
