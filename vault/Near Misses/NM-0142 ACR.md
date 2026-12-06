---
near_miss: "NM-0142"
symbol: "ACR"
contract: "0xB3697B1224D98E7006B74cfD8c613765280B5F04"
detected_at: "2026-12-05T07:42:50-05:00"
failed_check: "F3"
failed_detail: "liq $20,109 (need >=$30,000; filter (c) >=$20,000 ok)"
margin_diff: -9891
margin_diff_pct: -32.97
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 263.789
max_drawdown_pct: -10.426
chg_30m_pct: 199.589
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -12.2
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0142 ACR

Coin: [[ACR-b3695f04]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $20,109 (need >=$30,000; filter (c) >=$20,000 ok)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] FAIL: liq $20,109 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 44/20=2.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.3 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 263.789%, max drawdown -10.426%, 30m change 199.589%, first touch SL, hypothetical exit BREAKEVEN -12.2% → LOSS
