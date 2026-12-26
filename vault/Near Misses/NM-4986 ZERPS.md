---
near_miss: "NM-4986"
symbol: "ZERPS"
contract: "0x1595716Da5F25C3E22a17737C632C245033e326B"
detected_at: "2026-12-26T03:36:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/65=1.17 (need >=2)"
margin_diff: -0.831
margin_diff_pct: -41.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.287
max_drawdown_pct: 0.0
chg_30m_pct: 25.287
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.806
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4986 ZERPS

Coin: [[ZERPS-1595326b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/65=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.02 (need >=0.82)
- [[Rule F3]] PASS: liq $41,487 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/65=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.36 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.287%, max drawdown 0.0%, 30m change 25.287%, first touch TP, hypothetical exit TP 22.806% → WIN
