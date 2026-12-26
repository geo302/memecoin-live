---
near_miss: "NM-5039"
symbol: "Freenet"
contract: "0x6898E360Eb27B0C62A2973C0D9b2f13d3B999f7D"
detected_at: "2026-12-26T06:37:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/49=1.35 (need >=2)"
margin_diff: -0.653
margin_diff_pct: -32.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.969
max_drawdown_pct: 0.0
chg_30m_pct: 10.969
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.771
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5039 Freenet

Coin: [[Freenet-68989f7d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/49=1.35 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $41,221 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/49=1.35 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS NO_DATA: safety not verified (not blocking; missing: sellability not confirmed (GoPlus is_honeypot/cannot_sell_all not reported as 0; honeypot.is unavailable), is_mintable not reported, is_blacklisted not reported, transfer_pausable not reported, owner_change_balance not reported) [hp n/r]

## 30-minute tracking
status done, max gain 10.969%, max drawdown 0.0%, 30m change 10.969%, first touch neither, hypothetical exit F6_TIME 8.771% → WIN
