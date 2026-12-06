---
near_miss: "NM-0145"
symbol: "P=NIS"
contract: "0x46b3aEaE810edcF7D3e20FE2c6923a58c02524bb"
detected_at: "2026-12-05T12:12:32-05:00"
failed_check: "F3"
failed_detail: "liq $16,521 (need >=$30,000; filter (c) >=$20,000 FAIL)"
margin_diff: -13479
margin_diff_pct: -44.93
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.245
max_drawdown_pct: -41.696
chg_30m_pct: 42.39
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -14.81
hypothetical_outcome: "LOSS"
smart_wallet_count: 0
tags: ["near-miss", "failed/F3", "loss"]
---
# Near miss NM-0145 PNIS

Coin: [[PNIS-46b324bb]]  ·  Failed only: [[Rule F3]]  ·  [[Near Misses]]

Never traded. Failed **F3**: liq $16,521 (need >=$30,000; filter (c) >=$20,000 FAIL)

## All checks
- [[Rule F1]] PASS: 5m +50.26% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 5.15 (need >=0.82)
- [[Rule F3]] FAIL: liq $16,521 (need >=$30,000; filter (c) >=$20,000 FAIL)
- [[Rule F4]] PASS: buys/sells 326/103=3.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 67.245%, max drawdown -41.696%, 30m change 42.39%, first touch SL, hypothetical exit STOP -14.81% → LOSS
