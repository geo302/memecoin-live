---
near_miss: "NM-1681"
symbol: "GiGi"
contract: "0xD3f46f9CdfdBB2cA6516cd9DE33d4F0cD6230701"
detected_at: "2026-12-18T03:55:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/52=1.23 (need >=2)"
margin_diff: -0.769
margin_diff_pct: -38.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.647
max_drawdown_pct: 0.0
chg_30m_pct: 44.387
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.538
hypothetical_outcome: "WIN"
smart_wallet_count: 7
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1681 GiGi

Coin: [[GiGi-d3f40701]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/52=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $34,178 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/52=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 56.647%, max drawdown 0.0%, 30m change 44.387%, first touch TP, hypothetical exit TP 31.538% → WIN
