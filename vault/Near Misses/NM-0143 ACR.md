---
near_miss: "NM-0143"
symbol: "ACR"
contract: "0xB3697B1224D98E7006B74cfD8c613765280B5F04"
detected_at: "2026-12-05T09:13:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 186/124=1.50 (need >=2)"
margin_diff: -0.5
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "tracking"
max_gain_pct: 0.0
max_drawdown_pct: -19.152
chg_30m_pct: null
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.496
hypothetical_outcome: null
smart_wallet_count: 80
tags: ["near-miss", "failed/F4", "tracking"]
---
# Near miss NM-0143 ACR

Coin: [[ACR-b3695f04]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 186/124=1.50 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +53.42% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.65 (need >=0.82)
- [[Rule F3]] PASS: liq $63,514 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 186/124=1.50 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [tax 0.0/0.0%, top10 22.7%, LP locked 0% (info only, not a gate), hp n/r]

## 30-minute tracking
status tracking, max gain 0.0%, max drawdown -19.152%, 30m change None%, first touch SL, hypothetical exit STOP -14.496% → tracking
