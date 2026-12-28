---
near_miss: "NM-5112"
symbol: "Happyfeet"
contract: "0x0884dD77A354E9b57C70F06520529493E013Efe5"
detected_at: "2026-12-26T11:12:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 145/109=1.33 (need >=2)"
margin_diff: -0.67
margin_diff_pct: -33.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5112 Happyfeet

Coin: [[Happyfeet-0884efe5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 145/109=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +239% (need +50..+300), 1h +630% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.69 (need >=0.82)
- [[Rule F3]] PASS: liq $27,683 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 145/109=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.35 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
