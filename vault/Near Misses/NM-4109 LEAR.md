---
near_miss: "NM-4109"
symbol: "LEAR"
contract: "0x67b34C0fC3562099892FBceEBeb7045995a92731"
detected_at: "2026-12-24T00:36:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/45=1.29 (need >=2)"
margin_diff: -0.711
margin_diff_pct: -35.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.627
max_drawdown_pct: 0.0
chg_30m_pct: 8.627
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.476
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4109 LEAR

Coin: [[LEAR-67b32731]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/45=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +140% (need +50..+300), 1h +140% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,898 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/45=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 8.627%, max drawdown 0.0%, 30m change 8.627%, first touch neither, hypothetical exit F6_TIME 6.476% → WIN
