---
near_miss: "NM-2846"
symbol: "FROGBOY"
contract: "0x3108ec7AAc5949e0A6EE525Fc9699Ab42E5B3eC2"
detected_at: "2026-12-20T15:33:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/66=1.08 (need >=2)"
margin_diff: -0.924
margin_diff_pct: -46.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.73
max_drawdown_pct: 0.0
chg_30m_pct: 24.73
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.261
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2846 FROGBOY

Coin: [[FROGBOY-31083ec2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/66=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +139% (need +50..+300), 1h +139% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $36,015 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/66=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 24.73%, max drawdown 0.0%, 30m change 24.73%, first touch TP, hypothetical exit TP 22.261% → WIN
