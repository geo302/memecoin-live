---
near_miss: "NM-5130"
symbol: "ATTENTION"
contract: "0x9441e4132d6c3b35a211df26baadf8c2d508aac4"
detected_at: "2026-12-26T12:16:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/39=1.85 (need >=2)"
margin_diff: -0.154
margin_diff_pct: -7.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 15.561
max_drawdown_pct: 0.0
chg_30m_pct: 15.561
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.273
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5130 ATTENTION

Coin: [[ATTENTION-9441aac4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/39=1.85 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +155.3% (need +50..+300), 1h +155.3% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $25,211 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/39=1.85 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.81 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 15.561%, max drawdown 0.0%, 30m change 15.561%, first touch neither, hypothetical exit TIME_30M 13.273% → WIN
