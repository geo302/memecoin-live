---
near_miss: "NM-1682"
symbol: "CatFi"
contract: "0x65f250F4ffec76fE9705d24B78c117844cb5bf8d"
detected_at: "2026-12-18T03:59:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/67=1.13 (need >=2)"
margin_diff: -0.866
margin_diff_pct: -43.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.013
max_drawdown_pct: 0.0
chg_30m_pct: 35.013
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.339
hypothetical_outcome: "WIN"
smart_wallet_count: 10
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1682 CatFi

Coin: [[CatFi-65f2bf8d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/67=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +191% (need +50..+300), 1h +191% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $36,770 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/67=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.12 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 35.013%, max drawdown 0.0%, 30m change 35.013%, first touch TP, hypothetical exit TP 32.339% → WIN
