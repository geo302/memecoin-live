---
near_miss: "NM-0326"
symbol: "你好"
contract: "0xB2000000000000000000000F42cAF129173DC89b"
detected_at: "2026-12-09T09:27:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 375/327=1.15 (need >=2)"
margin_diff: -0.853
margin_diff_pct: -42.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 78.701
max_drawdown_pct: -20.782
chg_30m_pct: 78.701
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -0.585
hypothetical_outcome: "LOSS"
smart_wallet_count: 1
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-0326 coin

Coin: [[coin-b200c89b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 375/327=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +97.55% (need +50..+300), 1h +422% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 3.04 (need >=0.82)
- [[Rule F3]] PASS: liq $26,390 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 375/327=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status done, max gain 78.701%, max drawdown -20.782%, 30m change 78.701%, first touch SL, hypothetical exit BREAKEVEN -0.585% → LOSS
