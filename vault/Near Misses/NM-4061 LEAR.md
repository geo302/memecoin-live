---
near_miss: "NM-4061"
symbol: "LEAR"
contract: "0xF064eABe58267C95A09982d5566Cb3e57b4e26aE"
detected_at: "2026-12-23T22:03:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/55=1.15 (need >=2)"
margin_diff: -0.855
margin_diff_pct: -42.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.964
max_drawdown_pct: 0.0
chg_30m_pct: 24.964
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.49
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4061 LEAR

Coin: [[LEAR-f06426ae]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/55=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +142% (need +50..+300), 1h +142% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $35,854 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/55=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 24.964%, max drawdown 0.0%, 30m change 24.964%, first touch TP, hypothetical exit TP 22.49% → WIN
