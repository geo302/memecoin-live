---
near_miss: "NM-3036"
symbol: "MIRIN"
contract: "0x2d194EaC6436010C387514e35cA2542B957ACae4"
detected_at: "2026-12-21T05:20:05-05:00"
failed_check: "F4"
failed_detail: "buys/sells 74/67=1.10 (need >=2)"
margin_diff: -0.896
margin_diff_pct: -44.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.303
max_drawdown_pct: 0.0
chg_30m_pct: 21.303
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.901
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3036 MIRIN

Coin: [[MIRIN-2d19cae4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 74/67=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +215% (need +50..+300), 1h +215% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $39,809 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 74/67=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 21.303%, max drawdown 0.0%, 30m change 21.303%, first touch TP, hypothetical exit TP 18.901% → WIN
