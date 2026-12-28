---
near_miss: "NM-5406"
symbol: "clark"
contract: "0x37AA10446dEaFbbf95cCEA1767324CdC7887fF94"
detected_at: "2026-12-27T10:59:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/52=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.846
max_drawdown_pct: 0.0
chg_30m_pct: 40.846
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 26.983
hypothetical_outcome: "WIN"
smart_wallet_count: 3
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5406 clark

Coin: [[clark-37aaff94]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/52=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $40,740 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/52=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 40.846%, max drawdown 0.0%, 30m change 40.846%, first touch TP, hypothetical exit TP 26.983% → WIN
