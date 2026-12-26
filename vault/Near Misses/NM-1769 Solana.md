---
near_miss: "NM-1769"
symbol: "Solana"
contract: "0xFAC43b2037B79E9682BC2A1DeB07632d61b16bD7"
detected_at: "2026-12-18T09:53:54-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/64=1.16 (need >=2)"
margin_diff: -0.844
margin_diff_pct: -42.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -5.716
chg_30m_pct: -1.564
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.514
hypothetical_outcome: "LOSS"
smart_wallet_count: 31
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1769 Solana

Coin: [[Solana-fac46bd7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/64=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $38,249 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/64=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -5.716%, 30m change -1.564%, first touch neither, hypothetical exit F6_TIME -3.514% → LOSS
