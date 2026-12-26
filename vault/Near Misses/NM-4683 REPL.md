---
near_miss: "NM-4683"
symbol: "REPL"
contract: "0x26431aC6cBA197bdCbBaa59454B8d76AD7e49067"
detected_at: "2026-12-25T09:41:13-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/54=1.31 (need >=2)"
margin_diff: -0.685
margin_diff_pct: -34.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.535
max_drawdown_pct: 0.0
chg_30m_pct: 18.433
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.049
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4683 REPL

Coin: [[REPL-26439067]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/54=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +223% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $42,666 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/54=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 25.535%, max drawdown 0.0%, 30m change 18.433%, first touch TP, hypothetical exit TP 23.049% → WIN
