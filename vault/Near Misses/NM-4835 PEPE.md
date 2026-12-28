---
near_miss: "NM-4835"
symbol: "PEPE++"
contract: "0x9C85F0d2E49EA4C8DC12739c701E25Fb248eee97"
detected_at: "2026-12-25T19:50:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/62=1.29 (need >=2)"
margin_diff: -0.71
margin_diff_pct: -35.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.707
max_drawdown_pct: 0.0
chg_30m_pct: 17.707
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.376
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4835 PEPE

Coin: [[PEPE-9c85ee97]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/62=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $42,135 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/62=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 17.707%, max drawdown 0.0%, 30m change 17.707%, first touch neither, hypothetical exit TIME_30M 15.376% → WIN
