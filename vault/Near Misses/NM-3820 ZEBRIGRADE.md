---
near_miss: "NM-3820"
symbol: "ZEBRIGRADE"
contract: "0x5452d067fb1F8B91DEF1d15D8d9413fdb26078e5"
detected_at: "2026-12-23T06:33:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 58/48=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 58.433
max_drawdown_pct: 0.0
chg_30m_pct: 58.433
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.696
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3820 ZEBRIGRADE

Coin: [[ZEBRIGRADE-545278e5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 58/48=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +124% (need +50..+300), 1h +124% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $34,935 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 58/48=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 58.433%, max drawdown 0.0%, 30m change 58.433%, first touch TP, hypothetical exit TP 20.696% → WIN
